# PulseWire MVP Technical Decisions

This document locks the three implementation decisions that must be clear before
Phase 0 starts:

1. UDP session binding
2. Binary packet layout
3. Latency, jitter, and clock drift measurement

The goal is not to design every future feature. The goal is to make v0.1
measurable, debuggable, and hard to misimplement.

---

## 1. UDP Session Binding

### Decision

PulseWire v0.1 uses a control channel for room/session creation and a UDP audio
channel for real-time audio. UDP audio packets are accepted only after the server
binds a validated `user_id` to the client's observed UDP endpoint.

The bound endpoint is:

```text
client source IP + client source UDP port
```

### Control Join Flow

The client first joins through the control channel.

```text
Client -> Server: hello
Client -> Server: join_room
Server -> Client: join_success
```

`join_success` must include:

```json
{
  "type": "join_success",
  "room_id": "test-room",
  "room_id_hash": 305419896,
  "user_id": 1001,
  "session_id": 90000001,
  "udp_port": 40000,
  "udp_bind_token": "16-byte-random-token-as-32-hex-chars",
  "sample_rate": 48000,
  "channels": 1,
  "packet_frames": 64
}
```

Rules:

* `user_id` is unique within the server process lifetime.
* `session_id` is unique per join attempt.
* `udp_bind_token` is a 128-bit random token encoded as 32 lowercase hex chars.
* `udp_bind_token` expires if the client does not bind within 10 seconds.
* `room_id_hash` is not security-sensitive. It is a routing hint and must still
  be validated against the active session.

### UDP Bind Flow

After receiving `join_success`, the client sends a UDP bind packet to the
server's audio UDP port.

```text
Client -> Server UDP: packet_type = 5 udp_bind
Server -> Client UDP: packet_type = 6 udp_bind_ack
```

The `udp_bind` packet uses the standard binary header and a fixed binary payload:

```text
payload_size: 16
payload:      raw 16-byte udp_bind_token
```

The server accepts the bind only when all of the following are true:

* `magic == "PLSW"`
* `version == 1`
* `packet_type == 5`
* `room_id_hash` matches an active room candidate
* `user_id` and `session_id` identify a pending joined session
* token payload exactly matches the pending `udp_bind_token`
* token is not expired

On success, the server stores:

```text
session_id -> source_ip, source_udp_port, room_id, user_id, last_seen_at
```

After binding, audio packets are accepted only from that exact endpoint.

### Endpoint Rebinding

If the client's UDP source port changes, the old endpoint is not silently
accepted. The client must repeat the UDP bind flow.

Allowed rebinding cases:

* client explicitly sends `udp_rebind_request` over control
* server marks the session as unbound after UDP timeout
* client reconnects through the control channel

MVP behavior:

* Simple reconnect is acceptable.
* Seamless NAT rebinding is not required.
* Full NAT traversal is not part of v0.1.

### Packet Acceptance Rules

For `packet_type = 1 audio`, the server must reject packets when:

* endpoint is not bound
* source IP or UDP port differs from the bound endpoint
* `session_id`, `room_id_hash`, or `user_id` does not match the bound session
* protocol version is unsupported
* payload size does not match `frame_count * channels * 2`
* packet is too old for the server jitter buffer window

Rejected packets are counted in metrics and must not enter the mixer.

### Timeout Rules

Initial v0.1 timeouts:

```text
UDP bind timeout:       10 seconds after join_success
UDP keepalive interval: 2 seconds when no audio is flowing
UDP audio timeout:      5 seconds without audio or keepalive
Control timeout:        15 seconds without control ping/pong
```

If UDP times out but control is still alive, the session may remain in the room
as muted/unbound. If control times out, the user is removed from the room.

### Security Scope

The v0.1 token prevents accidental cross-session packet injection and endpoint
confusion. It is not encryption and does not protect audio contents on the
network.

Deferred:

* TLS control channel
* encrypted UDP audio
* signed audio packets
* account-level authentication
* full NAT traversal

---

## 2. Binary Packet Layout

### Decision

All UDP packets use one fixed-size little-endian binary header followed by an
optional payload.

Do not use C/C++ packed struct memory casts as the wire format. Encode and decode
fields explicitly by byte offset so the format is stable across compilers,
architectures, and languages.

### Header Version

```text
Protocol version: 1
Header size:      48 bytes
Byte order:       little endian
Alignment:        no implicit padding
```

### Header Layout

```text
Offset  Size  Type    Field
0       4     bytes   magic          "PLSW"
4       1     u8      version        1
5       1     u8      packet_type
6       2     u16     header_size    48
8       4     u32     room_id_hash
12      4     u32     user_id
16      8     u64     session_id
24      4     u32     sequence
28      8     u64     timestamp_us
36      4     u32     sample_rate
40      1     u8      channels
41      1     u8      format
42      2     u16     frame_count
44      4     u32     payload_size
```

Total:

```text
48 bytes
```

### Packet Types

```text
1 = audio
2 = ping
3 = pong
4 = keepalive
5 = udp_bind
6 = udp_bind_ack
7 = udp_bind_failed
```

### Audio Format Values

```text
0 = none
1 = PCM16 signed little endian
```

For `packet_type = 1 audio`:

```text
sample_rate:   48000
channels:      1
format:        1
frame_count:   64 or 128
payload_size:  frame_count * channels * 2
payload:       PCM16 little-endian mono samples
```

For control-like UDP packets such as bind, ping, pong, and keepalive:

```text
format:        0
frame_count:   0
sample_rate:   0
channels:      0
```

### Sequence Numbers

Each sender maintains an independent 32-bit sequence counter per packet stream.

MVP stream rules:

* client audio stream: one sequence counter per client session
* server audio stream: one sequence counter per destination user
* UDP bind and keepalive packets may use sequence `0`

Sequence wrap-around must be handled with modular comparison.

Late/lost packet comparison rule:

```text
delta = int32(received_sequence - expected_sequence)

delta == 0: expected packet
delta > 0:  packet gap; count missing packets
delta < 0:  late or duplicate packet
```

### Timestamp Semantics

`timestamp_us` is a monotonic microsecond timestamp from the sender.

Rules:

* It must not use wall-clock time.
* It is valid only within a sender session.
* It is used for jitter estimation and diagnostics.
* It is not used as the sole mixer scheduling clock in v0.1.

Server receive time is measured separately with the server's monotonic clock.

### Room Hash Rules

`room_id_hash` is a 32-bit stable hash of the room id string.

MVP rule:

* The control server still stores and validates the full `room_id`.
* `room_id_hash` is used only to route packets to a candidate room quickly.
* If a hash collision is detected among active rooms, the server must reject UDP
  binding for the colliding room and report a control-channel error.

Recommended hash for v0.1:

```text
FNV-1a 32-bit over UTF-8 room_id bytes
```

### Validation Checklist

Every received UDP packet must validate:

* datagram length >= 48
* `magic == "PLSW"`
* supported `version`
* `header_size == 48`
* known `packet_type`
* datagram length == `header_size + payload_size`
* audio payload size exactly matches frame format
* `sample_rate`, `channels`, and `format` match room settings for audio packets
* `session_id`, `room_id_hash`, and `user_id` match the bound session when
  packet type requires a bound session

Malformed packets are dropped and counted.

---

## 3. Latency, Jitter, And Clock Drift Measurement

### Decision

PulseWire v0.1 does not claim exact end-to-end acoustic latency. It reports a
consistent estimated latency budget and exposes enough metrics to tune the
system.

### Latency Budget

The UI must show estimated one-way playback latency as a budget, not as a hard
measurement.

For the receiver side, estimate:

```text
estimated_one_way_playback_latency_ms =
  estimated_network_one_way_ms
  + server_input_jitter_buffer_ms
  + server_processing_latency_ms
  + client_playback_jitter_buffer_ms
  + client_output_buffer_ms
```

For local capture-to-remote-playback diagnostics, also show:

```text
estimated_capture_to_remote_playback_ms =
  client_input_buffer_ms
  + packetization_wait_ms
  + estimated_network_one_way_ms
  + server_input_jitter_buffer_ms
  + server_processing_latency_ms
  + client_playback_jitter_buffer_ms
  + client_output_buffer_ms
```

Initial calculation:

```text
client_input_buffer_ms  = asio_input_buffer_frames / 48000 * 1000
client_output_buffer_ms = asio_output_buffer_frames / 48000 * 1000
packetization_wait_ms   = packet_frames / 48000 * 1000
estimated_network_one_way_ms = server_rtt_ms / 2
```

The UI should label these values as estimates.

### Initial Mode Budgets

64-frame low-latency mode:

```text
packet_frames:                  64
packet_duration:                1.33ms
server_input_jitter_buffer_ms:  1-3ms
client_playback_jitter_ms:      3-5ms
expected good-condition result: 10-20ms estimated capture-to-remote-playback
```

128-frame stable mode:

```text
packet_frames:                  128
packet_duration:                2.67ms
server_input_jitter_buffer_ms:  3-6ms
client_playback_jitter_ms:      8-15ms
expected good-condition result: 20-40ms estimated capture-to-remote-playback
```

No UI text may claim that 10ms is guaranteed.

### RTT Measurement

RTT is measured with UDP ping/pong when UDP is bound.

UDP ping:

```text
packet_type: 2
timestamp_us: client monotonic send time
payload_size: 0
```

UDP pong:

```text
packet_type: 3
timestamp_us: copied from received ping
payload_size: 0
```

The client calculates:

```text
rtt_ms = client_receive_monotonic_us - ping_timestamp_us
estimated_network_one_way_ms = rtt_ms / 2
```

RTT smoothing:

```text
display_rtt_ms = exponential moving average, alpha = 0.1
```

### Jitter Measurement

Jitter is calculated per received stream using packet transit variation.

For packet `i`:

```text
send_delta_us    = packet.timestamp_us - previous_packet.timestamp_us
arrival_delta_us = local_receive_us - previous_local_receive_us
variation_us     = abs(arrival_delta_us - send_delta_us)
jitter_us        = jitter_us + (variation_us - jitter_us) / 16
```

This follows the RTP-style estimator. Display jitter in milliseconds.

Rules:

* Keep separate jitter estimates for client receive and server receive.
* Ignore jitter samples across sequence gaps larger than 1 packet.
* Count late, duplicate, and missing packets separately.

### Server Mixer Scheduling

The server mixer runs on a server monotonic tick, not on client timestamps.

MVP mixer rule:

```text
one mixer tick = packet_frames at 48kHz
```

Each user has a `ServerJitterBuffer`.

At each mixer tick:

* read one frame block from each user's server jitter buffer
* if a user frame is missing or too late, substitute silence
* sum active user frames into `total_mix`
* send `total_mix - user_frame` to each user

This keeps the mixer deterministic even when client clocks differ.

### Clock Drift Measurement

Clock drift correction is deferred, but drift visibility is required in v0.1.

Each client must track:

```text
capture_ring_fill_frames
playback_jitter_fill_frames
playback_underrun_count
playback_overrun_count
```

Each server user stream must track:

```text
server_jitter_fill_frames
server_jitter_target_frames
late_packet_count
dropped_packet_count
missing_packet_count
```

Drift warning heuristic:

```text
If playback_jitter_fill_frames trends upward or downward for more than
30 seconds while network jitter is stable, mark possible clock drift.
```

The first implementation should expose this as a metric only:

```text
possible_clock_drift: true | false
drift_trend: filling | draining | stable
```

Deferred drift correction:

* adaptive jitter buffer
* sample slip/drop
* time-stretching
* resampling-based drift correction

### Metrics Required Before Tuning

The following metrics must exist before claiming latency improvements:

Client:

```text
server_rtt_ms
estimated_network_one_way_ms
estimated_capture_to_remote_playback_ms
receive_jitter_ms
packet_loss_percent
playback_jitter_buffer_ms
playback_jitter_fill_frames
playback_underrun_count
playback_overrun_count
possible_clock_drift
```

Server:

```text
mixer_tick_duration_ms
server_processing_latency_ms
per_user_receive_jitter_ms
per_user_server_jitter_fill_frames
per_user_late_packet_count
per_user_dropped_packet_count
per_user_missing_packet_count
per_user_last_packet_age_ms
```

---

## Implementation Priority Update

Before ASIO work begins, Phase 0 must produce:

```text
1. protocol encoder/decoder with tests
2. UDP bind/ack flow with tests
3. simulated client capable of sending PCM silence/test tone packets
4. latency/jitter metric structs
5. sequence wrap-around tests
6. packet validation tests
```

This keeps the audio engine and network protocol from being coupled too early.
