# AOEther Wire Format Specification

**Status:** v1.5 draft — aligned with [`design.md`](design.md) v1.5
**Purpose:** Byte-level reference for implementers of talkers, receivers, and test tools.

This document specifies the AOEther wire format at the level of detail needed to build an interoperable implementation. For architectural rationale, see [`design.md`](design.md).

AOEther has two wire protocols that coexist on the same interface:

- **Data frames** (EtherType `0x88B5`, §"AoE header") carry audio samples from talker to receiver.
- **Control frames** (EtherType `0x88B6`, §"Control frames") carry small messages between endpoints, currently only UAC2-shape clock-discipline feedback from receiver to talker. This frame class is new in v1.3 and supports Mode C clock discipline (see `design.md` §"Clock architecture").

## Transport encapsulation

The 16-byte AoE header and its audio payload are identical across all transport modes. Only the outer wrapper varies.

```
Mode 1 (L2, M1–M3 default):
┌──────────────────┬──────────────────┬──────────┬───────────┐
│ Ethernet header  │ AoE header       │ Audio    │ Padding & │
│ (14 bytes)       │ (16 bytes)       │ payload  │ FCS       │
└──────────────────┴──────────────────┴──────────┴───────────┘
  EtherType = 0x88B5

Mode 2 (AVTP, M5+):
┌──────────────────┬────────────────────────┬──────────┬─────┐
│ Ethernet header  │ AVTP header + AAF      │ Audio    │ FCS │
│ (14 bytes)       │ or vendor-DSD subtype  │ payload  │     │
└──────────────────┴────────────────────────┴──────────┴─────┘
  EtherType = 0x22F0

Mode 3 (IP/UDP, M4+):
┌──────────────────┬──────────┬──────┬──────────────────┬──────────┬─────┐
│ Ethernet header  │ IPv4/v6  │ UDP  │ AoE header       │ Audio    │ FCS │
│ (14 bytes)       │ (20/40B) │ (8B) │ (16 bytes)       │ payload  │     │
└──────────────────┴──────────┴──────┴──────────────────┴──────────┴─────┘
  UDP port = 8805 (interim, pending IANA)

Mode 4 (RTP/AES67, M9, PCM only):
┌──────────────────┬──────────┬──────┬──────────────────┬──────────┬─────┐
│ Ethernet header  │ IPv4/v6  │ UDP  │ RTP (AES67)      │ PCM      │ FCS │
│ (14 bytes)       │          │      │ (12 bytes)       │ payload  │     │
└──────────────────┴──────────┴──────┴──────────────────┴──────────┴─────┘
  No AoE header; RTP payload type and format per AES67 profile.
```

Modes 1, 3, and the DSD vendor-subtype path of Mode 2 carry the same AoE header and any supported format code (PCM, DoP, native DSD). The PCM path of Mode 2 carries IEEE 1722 AVTP AAF instead — see §"Mode 2 (AVTP AAF)" below. Mode 4 is a separate PCM-only encoding for AES67 interop; see AES67 / RFC 3190 for RTP payload details. This document covers the AoE header (§"AoE header"), the AAF header (§"Mode 2 (AVTP AAF)"), and the shared AoE-C control header (§"Control frames").

**Destination address:**
- Mode 1 / Mode 2: Ethernet unicast for point-to-point; multicast MAC range `01:1B:19:00:00:00/40` (AVTP reserved) for future multicast streams.
- Mode 3: IPv4 unicast, IPv4 multicast (`239.0.0.0/8`), IPv6 unicast, or IPv6 multicast (`ff0e::/16`).
- Mode 4: per AES67 — IPv4 multicast `239.0.0.0/8` typical.

**QoS marking:** Mode 3 talkers set DSCP `EF` (Expedited Forwarding, 0x2E) on egress packets to encourage WMM AC_VO prioritization on WiFi and priority handling on DSCP-aware wired switches.

**Frame size:** Standard 1500-byte MTU. Minimum Ethernet frame (64 bytes including header and FCS) is satisfied by padding when payload is small. Jumbo frames are not used in any AOEther configuration.

## AoE header (16 bytes)

All multi-byte integer fields are big-endian.

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|    Magic      |    Version    |          Stream ID            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                       Sequence Number                         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                      Presentation Time                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Channel Count |    Format     | Payload Count |    Flags      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### Field reference

| Offset | Field | Size | Type | Notes |
|--------|-------|------|------|-------|
| 0 | Magic | 1 | `u8` | Constant `0xA0`. Receivers MUST discard frames with any other value. |
| 1 | Version | 1 | `u8` | Protocol version. Currently `0x01`. Receivers SHOULD discard frames with unrecognized versions. |
| 2 | Stream ID | 2 | `u16` BE | Identifies the logical audio stream. Allocated by the talker at stream setup. |
| 4 | Sequence Number | 4 | `u32` BE | Monotonically increasing **per packet** (not per microframe), wraps at 2^32. Every wire packet — including every fragment of a split microframe — takes the next sequence number. Receivers use this to detect loss. See §"Cadence" for how this interacts with fragmentation. |
| 8 | Presentation Time | 4 | `u32` BE | Low 32 bits of the gPTP timestamp (nanoseconds) at which the first sample in this packet should be presented. Zero when no PTP is available (M1–M2). |
| 12 | Channel Count | 1 | `u8` | Number of audio channels, 1 to 64. |
| 13 | Format | 1 | `u8` | Format code; see table below. |
| 14 | Payload Count | 1 | `u8` | Format-dependent: samples per channel for PCM/DoP; DSD bytes per channel for native DSD. |
| 15 | Flags | 1 | `u8` | Bitmask; see below. |

### Format codes

| Code | Format | Payload semantics |
|------|--------|-------------------|
| `0x00` | Reserved | Must not appear on the wire |
| `0x10` | PCM s16le | Signed 16-bit little-endian, 2 bytes/sample |
| `0x11` | PCM s24le-3 | Signed 24-bit little-endian, packed into 3 bytes/sample |
| `0x12` | PCM s24le-4 | Signed 24-bit little-endian, padded in 4 bytes/sample (high byte = 0) |
| `0x13` | PCM s32le | Signed 32-bit little-endian, 4 bytes/sample |
| `0x20` | DoP-DSD64 | PCM s24le-3 at 176.4 kHz carrying DSD bits with markers |
| `0x21` | DoP-DSD128 | PCM s24le-3 at 352.8 kHz |
| `0x22` | DoP-DSD256 | PCM s24le-3 at 705.6 kHz |
| `0x23` | DoP-DSD512 | PCM s24le-3 at 1411.2 kHz (requires host/DAC support for this rate) |
| `0x30` | Native DSD64 | Raw DSD bitstream at 2.8224 MHz/channel, MSB-first |
| `0x31` | Native DSD128 | Raw DSD at 5.6448 MHz/channel |
| `0x32` | Native DSD256 | Raw DSD at 11.2896 MHz/channel |
| `0x33` | Native DSD512 | Raw DSD at 22.5792 MHz/channel |
| `0x34` | Native DSD1024 | Raw DSD at 45.1584 MHz/channel |
| `0x35` | Native DSD2048 | Raw DSD at 90.3168 MHz/channel |

Unassigned format codes are reserved for future use. Receivers MUST discard frames with unrecognized format codes (and MAY log a diagnostic).

### Flags byte

```
Bit 0 (LSB): last-in-group
Bit 1:       discontinuity
Bit 2:       marker
Bits 3-7:    reserved (must be 0 on transmit, ignored on receive)
```

- **last-in-group (bit 0):** Set on the final packet of a microframe when a single microframe's audio is split across multiple packets (see §"Cadence" for the fragmentation rules). For a non-fragmented microframe the only packet in the group is also the last in the group, so the bit is always set. Equivalently: receivers MAY treat this bit as "microframe boundary" — the packet after a `last-in-group=1` starts a new group.
- **discontinuity (bit 1):** Set by the talker when it knows there's a gap in continuity (e.g., after a talker restart or source reconnect). Receivers use this to reset jitter buffer state without reporting an underrun.
- **marker (bit 2):** Application-defined. May be used in future for stream-level metadata (e.g., stream start, loudness event). Receivers pass through.

## Payload encoding

Payload immediately follows the 16-byte header with no alignment padding.

### PCM and DoP

Samples are interleaved by channel, little-endian, signed. Total payload length in bytes:

```
length = channel_count × bytes_per_sample × payload_count
```

where `bytes_per_sample` is 2 (`s16le`), 3 (`s24le-3`), or 4 (`s24le-4`, `s32le`) per format code.

**Channel ordering:** Standard ITU-R BS.2051 / SMPTE conventions for common layouts:

- Stereo: L, R
- 5.1: L, R, C, LFE, Ls, Rs
- 7.1: L, R, C, LFE, Ls, Rs, Lss, Rss
- 7.1.4: L, R, C, LFE, Ls, Rs, Lss, Rss, Ltf, Rtf, Ltr, Rtr
- 22.2: per SMPTE ST 2036-2 channel numbering

For configurations outside these standards, a channel map is advertised via the control plane and carried out-of-band from the audio wire format.

**DoP encoding** uses the `PCM s24le-3` layout with alternating marker bytes (`0x05` / `0xFA`) in the high byte of each 24-bit sample and DSD bits in the low 16 bits. The receiver's DAC detects DoP by the marker byte pattern and switches to DSD playback automatically.

### Native DSD

Payload is the raw DSD bitstream, interleaved by channel **at byte granularity**, MSB-first within each byte. For a 2-channel DSD stream with `payload_count = N` the payload is:

```
L[0] R[0] L[1] R[1] ... L[N-1] R[N-1]
```

For `C` channels and `N` bytes per channel the payload is `C × N` bytes total, with per-byte round-robin interleave across channels. This matches `SND_PCM_FORMAT_DSD_U8` exactly, so a receiver using that ALSA format can pass the payload to `snd_pcm_writei` with no reorder. Receivers using `SND_PCM_FORMAT_DSD_U16_*` or `DSD_U32_*` MUST transpose at the corresponding granularity (2 or 4 bytes per channel) before writing.

Bit order within each byte is MSB-first: the high bit of the byte is the older DSD sample, the low bit is the newer. This is opposite of the Sony DSF file format (which stores DSD LSB-first) — implementations ingesting DSF files must bit-reverse each byte on read.

Total payload length:

```
length = channel_count × payload_count
```

where `payload_count` is the number of DSD bytes per channel in this packet (each byte carries 8 DSD bits).

DSD rate determines average bytes per microframe per channel:

| Format | Bytes/microframe/channel (avg) |
|--------|-------------------------------:|
| Native DSD64 | 44.1 |
| Native DSD128 | 88.2 |
| Native DSD256 | 176.4 |
| Native DSD512 | 352.8 |
| Native DSD1024 | 705.6 |
| Native DSD2048 | 1411.2 |

Because these are non-integer, the talker alternates packet sizes (e.g., 44 and 45 bytes) to achieve the average rate over time. The exact alternation pattern is implementation-defined; receivers MUST accept any legal `payload_count` ≥ 1.

## Cadence and fragmentation

One *microframe* of audio is the nominal output of a 125 µs USB High-Speed period. The talker emits microframes at 8000 groups per second per stream, aligned to the USB microframe cadence on the receiver's USB OUT path.

Each microframe's audio travels in one *group* of one or more data packets. A group is always at least one packet — in the common case where `payload_count × channels × bytes_per_sample + header + Ethernet overhead` fits in the MTU *and* `payload_count ≤ 255`, every group is a single packet with `last-in-group=1`.

Two conditions force fragmentation:

1. **`payload_count` overflow.** The field is `u8`, so DSD formats above DSD256 (which need 352.8 + bytes/channel/microframe) cannot be carried in a single packet regardless of MTU.
2. **MTU overflow.** A microframe that would produce a payload larger than `1500 − header` bytes must be split. Very-high-rate multichannel PCM (e.g., 22.2 at 192 kHz) and DSD1024/2048 both hit this.

### Fragmentation rules

When a talker produces a microframe with `pc` bytes-or-samples per channel:

- Compute `max_frag_pc = min(255, floor((1500 − 14 − 16) / (channels × bytes_per_sample)))` for Mode 1 / Mode 3. (For Mode 3 subtract the IP/UDP overhead additionally — AOE talkers use `floor((MTU − L3 − L4 − 16) / (channels × bytes_per_sample))`.)
- Fragment count `K = ceil(pc / max_frag_pc)`.
- Distribute `pc` across K fragments so no fragment exceeds `max_frag_pc`. The canonical distribution is front-loaded: the first `pc mod K` fragments get `ceil(pc/K)`; the remainder get `floor(pc/K)`. Receivers MUST NOT depend on the exact distribution, only on the invariant that each fragment's `payload_count ≥ 1` and `≤ max_frag_pc`.
- Emit the K fragments in immediate succession. Each fragment is a complete, standalone AoE data frame:
  - Consecutive `sequence` numbers `seq..seq+K-1` (the stream's packet counter advances once per fragment, not once per group).
  - Same `stream_id`, `channel_count`, `format`, `presentation_time` across all fragments of the group.
  - Per-fragment `payload_count` from the distribution above.
  - `flags.last-in-group = 0` on fragments `0..K-2`; `= 1` on fragment `K-1`.
- Payload for fragment `k` is a contiguous byte range from the microframe's interleaved audio, starting at sample-or-byte offset `sum(frag_pc[0..k-1])` per channel. This works because AoE's per-sample (PCM) / per-byte (DSD) channel interleave means the first N samples-or-bytes of every channel are always the leading `N × channels × bytes_per_sample` bytes of the microframe buffer.

### Receiver handling

No group-level reassembly state is required. Each fragment is a valid AoE data frame on its own, and writing its payload to ALSA/USB produces the correct continuous audio stream — fragments arrive in order, their per-channel byte ranges concatenate losslessly, and the sum of per-fragment `payload_count`s equals the microframe's `pc`. Receivers MAY surface `last-in-group=0` packet counts as a stat.

Fragment loss is noted by the existing per-packet sequence-gap detection. A missing middle fragment produces a short write at ALSA for that microframe; a missing last fragment likewise. Both are equivalent to a tiny underrun and recovered by ALSA's own buffer management.

### Examples

Frame sizes below include the 14-byte Ethernet header, 16-byte AoE header, and 4-byte FCS (30 B) but are quoted inclusive of FCS to match the §"Frame size examples" table convention.

- **Stereo PCM 48 kHz/24, nominal.** `pc=6` samples, payload = 36 B, fits MTU, `max_frag_pc ≥ 246` → K=1. Single packet with `last-in-group=1`.
- **Stereo DSD512, nominal.** `pc≈353` bytes/ch. `max_frag_pc = min(255, floor(1470/2)) = 255` → K=2. Fragment 0: 177 B/ch, total payload 354 B, frame 388 B, `last-in-group=0`. Fragment 1: 176 B/ch, total payload 352 B, frame 386 B, `last-in-group=1`.
- **Stereo DSD1024, nominal.** `pc≈706` bytes/ch. `max_frag_pc = min(255, 735) = 255` → K=3. Fragments of 236 B, 235 B, 235 B per channel. Frame sizes 506/504/504 B. Last fragment has `last-in-group=1`.
- **Stereo DSD2048, nominal.** `pc≈1411` bytes/ch. K=6. Fragments of 236 B once then 235 B × 5 per channel. Frame sizes 506 B then 504 B × 5.

## Frame size examples

| Configuration | Payload length | Frame length (incl. 14B Eth + 16B AoE + 4B FCS) |
|---------------|---------------:|------------------------------------------------:|
| Stereo PCM 48 kHz/24 | 36 B | 70 B (padded to 64-byte minimum) |
| 5.1 PCM 48 kHz/24 | 108 B | 142 B |
| 7.1 PCM 48 kHz/24 | 144 B | 178 B |
| 7.1.4 PCM 48 kHz/24 | 216 B | 250 B |
| 22.2 PCM 48 kHz/24 | 432 B | 466 B |
| 32ch PCM 48 kHz/24 | 576 B | 610 B |
| 32ch PCM 96 kHz/24 | 1152 B | 1186 B |
| Stereo Native DSD64 | 88 B | 122 B |
| Stereo Native DSD256 | 352 B | 386 B |
| Stereo Native DSD512 | 706 B total → 2 frags of ~353 B | 2 × ~387 B |
| Stereo Native DSD1024 | 1411 B total → 3 frags of ~471 B | 3 × ~505 B |
| Stereo Native DSD2048 | 2822 B total → 6 frags of ~471 B | 6 × ~505 B |

## Mode 2 (AVTP AAF)

When the talker is configured with `--transport avtp`, PCM streams are emitted as IEEE 1722-2016 AVTP AAF frames on EtherType `0x22F0` instead of the AOE wrapper. This is what makes a stream visible to off-the-shelf Milan listeners (Hive-controlled MOTU AVB interfaces, L-Acoustics speakers, audiophile devices that speak Milan, etc.). The control plane (AVDECC entity model, stream reservation) is **not** implemented in M5 — the talker emits frames as if AVDECC had already negotiated the stream, and the listener must be told out-of-band which stream ID and listener-side talker MAC to subscribe to. AVDECC integration arrives in M7.

DSD streams continue to use Mode 1 / Mode 3; AAF doesn't carry DSD.

### AVTP-AAF header (24 bytes)

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   subtype     |sv|version|mr|rsv|tv|  sequence_num |   rsv  |tu|
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                          stream_id                            |
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                       avtp_timestamp                          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   format    | nsr  | rsv |     channels_per_frame  | bit_depth|
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|       stream_data_length      |sp|         reserved           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

| Offset | Field | Width | Notes |
|---|---|---|---|
| 0 | subtype | 8 | `0x02` (AAF) |
| 8 | sv | 1 | `1` (stream_id valid) |
| 9 | version | 3 | `0` (AVTPv0) |
| 12 | mr | 1 | media reset; toggled on stream restart, `0` otherwise |
| 15 | tv | 1 | `1` if `avtp_timestamp` is valid; set when the talker runs `--ptp` (CLOCK_TAI via phc2sys), else `0` |
| 16 | sequence_num | 8 | per-stream packet counter, wraps at 256 |
| 31 | tu | 1 | timestamp uncertain; `0` for valid, `1` while gPTP is unlocked |
| 32 | stream_id | 64 | AOEther mints `(src_mac << 16) | stream_id` until M7 |
| 96 | avtp_timestamp | 32 | gPTP/TAI nanoseconds (low 32 bits) = presentation time of the first sample; `0` when `tv=0` |
| 128 | format | 8 | `0x03` (INT_24) for our s24 PCM; `0x04` INT_16, `0x02` INT_32, `0x01` FLOAT_32 also defined by spec |
| 136 | nsr | 4 | sample-rate code (Table below) |
| 144 | channels_per_frame | 10 | 1..1023 |
| 152 | bit_depth | 8 | bits actually used per sample (24 for our INT_24) |
| 160 | stream_data_length | 16 | bytes of PCM payload following the header |
| 176 | sp | 1 | sparse mode; `0` for normal |

Bit packing follows IEEE 1722-2016 Table 18 — the 32-bit `format / nsr / cpf / bit_depth` word at octets 16-19 packs as: format in the high byte, nsr in the next nibble, two reserved bits, then 10 bits of channels_per_frame, then 8 bits of bit_depth. The 32-bit `stream_data_length / sp / reserved` word at octets 20-23 carries the data length in the high half. The `common/avtp.c` helpers `avtp_aaf_hdr_build()` / `avtp_aaf_hdr_parse()` produce and consume this layout.

### NSR codes

| Code | Rate (Hz) |
|---:|---:|
| `0x01` | 8000 |
| `0x02` | 16000 |
| `0x03` | 32000 |
| `0x04` | 44100 |
| `0x05` | 48000 |
| `0x06` | 88200 |
| `0x07` | 96000 |
| `0x08` | 176400 |
| `0x09` | 192000 |
| `0x0A` | 24000 |

### Sample byte order

**AAF samples are big-endian on the wire.** AOEther's source/sink path (ALSA `S24_3LE`) is little-endian, so the talker byte-swaps each 3-byte sample on AVTP egress and the receiver byte-swaps on AVTP ingress. This is the only data-path divergence between Mode 1/3 (which keep ALSA-native LE on the wire) and Mode 2.

### Mode C feedback over AVTP

AOEther's Mode C clock-discipline FEEDBACK frames continue to flow on EtherType `0x88B6` (see §"Control frames") regardless of data transport. A Milan listener that receives an AVTP stream from AOEther will simply ignore the unknown EtherType — it has no effect on AVTP framing or playback. When AOEther is the *receiver* and the talker is a third-party Milan device, FEEDBACK frames are still emitted but the third-party talker will ignore them; in that deployment Mode C is inactive and the AOEther receiver depends on the Milan talker's gPTP-disciplined media clock for stability.

### Stream addressing

Milan typically uses multicast destination MACs in the AVTP-reserved range `91:E0:F0:00:00:00/40`. AOEther's talker accepts any unicast or multicast MAC via `--dest-mac`; it does not register addresses with a switch via MSRP (that's Avnu/Milan controller territory and arrives no earlier than M7 alongside AVDECC).

## Mode 4 (RTP / AES67)

When `--transport rtp` is selected (M9 Phase A), PCM streams are emitted as plain RFC 3550 RTP over UDP with an RFC 3190 L24 payload, matching the AES67 data-plane profile. There is no AOEther-specific framing on top — a strict AES67 listener sees a standard RTP audio stream.

### RTP header (12 bytes)

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|V=2|P|X|  CC   |M|     PT      |       sequence number         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                           timestamp                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                             SSRC                              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

AOEther's emitter sets V=2, P=0, X=0, CC=0, M=0, PT=96 (dynamic, default). SSRC is a stable 32-bit identifier derived from the talker's MAC XOR'd with the stream ID — survives restarts at the same iface. RTP timestamp advances by `payload_count` samples per packet at the stream's sample rate.

### Payload

L24: signed 24-bit PCM, big-endian on the wire, channel-interleaved. Total payload bytes = `channels × payload_count × 3`. The talker byte-swaps on egress from ALSA's `S24_3LE`; the receiver byte-swaps on ingress. This is the same direction and mechanism as Mode 2 AAF.

L16 is wire-format-supported (helpers provided in `common/rtp.c`) but not yet exposed as a `--format` option — AOEther's PCM lock is s24 today.

### Packet cadence (PTIME)

| PTIME | Packets/second | AES67 profile | AOEther `--ptime` |
|---|---|---|---|
| 1 ms | 1000 | default | 1000 (default for Mode 4) |
| 125 µs | 8000 | low-latency | 125 |

Mode 4 does **not** use fragmentation. Configs whose per-packet payload would exceed 1500-byte MTU are rejected at talker startup. The fragmentation path is AoE-only (Modes 1/3).

### Addressing

AES67 typically uses IPv4 multicast in `239.X.X.X` on UDP port 5004. AOEther accepts any unicast or multicast IPv4/IPv6 destination via `--dest-ip`. Receivers optionally join a group via `--group`; for unicast deployments `--group` is omitted and receivers bind to the UDP port.

SAP discovery (`--announce-sap` / `--list-sap`) follows the same family: an IPv4 destination announces on `239.255.255.255:9875` with an `IN IP4` SDP; an IPv6 destination announces on `[ff0e::2:7ffe]:9875` (RFC 2974 §3 global scope) with an `A=1` SAP header and an `IN IP6` SDP. The listener opens both families when present and dedupes sessions by `(family, origin, msg-id)`.

### What is not in Mode 4 today

- **Mode C clock feedback** — disabled entirely under `--transport rtp`. AES67 expects PTP, not UAC2-style feedback. Receivers do not emit 0x88B6 frames when running in RTP mode.

### DXD and DSD-over-DoP (M9 Phase E)

Mode 4 carries **DXD** PCM (352.8 / 384 kHz, 24-bit) on the same L24 wire format as the AES67-baseline 48/96 kHz path — only the rate changes. SDP advertises `L24/352800/<channels>` or `L24/384000/<channels>`; receivers that don't support those rates in their decoder will reject the session, those that do play it as PCM.

**DSD over Mode 4** rides as DoP-encoded L24 PCM at the carrier rate per [DoP v1.1](https://dsd-guide.com/sites/default/files/white-papers/DoP_open_Standard_1v1.pdf). Each L24 sample carries one DoP frame:

```
 byte 0 (MSB)  byte 1        byte 2 (LSB)
+------------+--------------+--------------+
| marker     | DSD bits 0-7 | DSD bits 8-15|
| 0xFA / 0x05|              |              |
+------------+--------------+--------------+
```

The marker alternates per frame across **all** channels of a given frame: frame F uses marker M, frame F+1 uses the other marker, and so on. AOEther emits `0xFA` on even frames and `0x05` on odd; listeners detect either polarity and the alternation rather than a fixed starting phase.

The L24 carrier rate is the DSD bit rate divided by 16 (i.e. DSD byte rate / 2), since each L24 frame carries 16 DSD bits per channel:

| DSD format | DSD bit rate | DSD byte rate | DoP carrier (L24) | Notes |
|---|---|---|---|---|
| DSD64 | 2.8224 MHz | 352800 Hz | 176400 Hz | Standard Ravenna |
| DSD128 | 5.6448 MHz | 705600 Hz | 352800 Hz | Standard Ravenna; same rate as DXD |
| DSD256 | 11.2896 MHz | 1411200 Hz | 705600 Hz | Merging Ravenna max |
| DSD512 | 22.5792 MHz | 2822400 Hz | 1411200 Hz | **Out of AES67/Ravenna spec**; supported for non-Merging gear |

DoP is **content-level**, not signaled in SDP. The talker advertises plain L24 at the carrier rate; the listener detects DoP from the marker pattern in the high byte of each sample. No new SDP attributes are introduced.

**DSD byte layout** within DoP frames matches AOEther's AOE wire DSD layout (`byte_i * channels + c`, MSB-first within each byte). For each L24 frame `f`, the encoder reads two DSD-byte rows (`byte_i = 2f` and `byte_i = 2f+1`) for every channel and packs them under the marker. The decoder reverses the operation. This layout choice means the DoP encoder/decoder in `common/dop.{h,c}` can drive Modes 1/3 in addition to Mode 4 if those paths are later activated; the shared DSD I/O contract is the AOE wire layout.

**Receiver output paths** for DoP-carrying Mode 4 streams:

- **Passthrough (default)**: write the byte-swapped L24 stream to ALSA as `SND_PCM_FORMAT_S24_3LE` at the carrier rate. Any DoP-capable USB DSD DAC sees the marker pattern in the most-significant byte and switches to DSD internally.
- **`--unwrap-dop`**: run the DoP decoder, recover native DSD bytes (AOE-wire layout), and feed the existing `SND_PCM_FORMAT_DSD_U*` ALSA repack. For DACs that prefer native DSD over DoP-as-PCM.

**MTU and ptime** at high carrier rates: 1 ms ptime exceeds 1500-byte MTU above 192 kHz stereo. Use `--ptime 250` for DXD / DSD128-DoP / DSD256-DoP stereo (≤1059 B/packet), `--ptime 125` for DSD512-DoP stereo (1059 B), or rely on the M10 multi-stream split for multichannel DXD. The talker's startup MTU check rejects configs that exceed 1500 B at the chosen ptime.

**Format codes 0x20..0x23** in the AoE-header table above are reserved for DoP-in-AOE-modes (Modes 1/3) and are not currently emitted or accepted by the talker / receiver. The Mode 4 DoP path documented here uses standard L24 PCM payload (no AOE-format-code field involved); only the L24 sample content is special.

### Multi-stream SDP bundling (M10)

AES67 streams are capped at 8 channels per RTP session. Channel counts above 8 (7.1.4 = 12 ch, 7.1.6 = 14 ch, 9.1.6 = 16 ch, 22.2 = 24 ch) split across multiple substreams at the SDP layer. M10 defines the bundling convention.

One SDP session contains N `m=audio` sections, one per substream. Each substream carries at most 8 channels, first-fit (a 14 ch source splits 8 + 6 by default; `--channels-per-stream` overrides). Each `m=` line gets an `a=mid:<id>` tag; session-level `a=group:LS <mid1> <mid2> …` declares lip-sync grouping per RFC 5888 §5.2. Per-`m=` `c=` lines carry distinct multicast groups when substreams are addressed independently (the default via `--dest-ip-base`).

Timestamp alignment is the core wire-level invariant: RTP timestamps across all substreams in a bundle share the same base and advance in lockstep. A listener reassembling channels from multiple substreams keys its demux off the common timestamp, not per-substream sequence numbers. SSRCs and sequence numbers are independent per substream. PTIME and payload type are identical across all substreams in a bundle (enforced at talker startup).

Example SDP for a 7.1.6 (14 ch) bundle split 8 + 6 across two substreams at 48 kHz / L24, 1 ms PTIME, PTP-disciplined:

```
v=0
o=- 1714000000 1 IN IP4 192.168.1.100
s=AOEther 7.1.6
c=IN IP4 192.168.1.100
t=0 0
a=group:LS 1 2
a=ts-refclk:ptp=IEEE1588-2008:00-1B-21-FF-FE-12-34-56:0
a=mediaclk:direct=0
m=audio 5004 RTP/AVP 96
c=IN IP4 239.10.20.10/32
a=mid:1
a=rtpmap:96 L24/48000/8
a=ptime:1
m=audio 5006 RTP/AVP 96
c=IN IP4 239.10.20.11/32
a=mid:2
a=rtpmap:96 L24/48000/6
a=ptime:1
```

Listeners that ignore `a=group:LS` can still bind substreams individually and will reproduce audio correctly (the timestamp alignment invariant is on the wire, not in the SDP). They will not assert lip-sync-group semantics — so if a listener binds only one of the two substreams and plays it against a local reference, cross-substream phase coherence cannot be guaranteed from the listener's side. Phase-D interop testing characterises per-manufacturer handling of the group line; see `docs/recipe-multichannel-aes67.md`.

## Control frames

Control frames carry out-of-band signaling between endpoints. They share the Ethernet wire with data frames but use a distinct EtherType (`0x88B6`) and a distinct header magic byte (`0xA1` vs. `0xA0`), so the two classes are trivially separable by any receiver. Implementations that do not understand a given control frame type MUST discard it without affecting the audio path.

The only control frame type defined in v1.3 is **FEEDBACK** (type `0x01`), which carries clock-discipline feedback from the receiver to the talker. It mirrors USB UAC2 HS async-feedback format directly — a Q16.16 samples-per-1ms value — so receivers with a real UAC2 feedback path can forward the DAC's feedback value with no unit conversion.

### Transport encapsulation

```
Mode 1 (L2, M1+):
┌──────────────────┬──────────────────┬──────────────────────┐
│ Ethernet header  │ AoE-C header     │ Padding & FCS        │
│ (14 bytes)       │ (16 bytes)       │ (to 64-byte min)     │
└──────────────────┴──────────────────┴──────────────────────┘
  EtherType = 0x88B6
```

Mode 3 (IP/UDP, M4) carries AoE-C frames as UDP datagrams on the same port as data frames (interim 8805), disambiguated by the magic byte (`0xA1` for control vs `0xA0` for data). Feedback always flows unicast from each receiver to the talker, regardless of whether data is carried unicast or multicast; in multicast deployments the talker aggregates FEEDBACK across all subscribed receivers and takes the slowest non-stale rate.

Destination: unicast to the peer's MAC (receiver → talker, talker → receiver for future frame types).

### AoE-C header (16 bytes)

All multi-byte integer fields are big-endian.

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|    Magic      |    Version    |  Frame Type   |    Flags      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Stream ID            |           Sequence            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Value (frame-type-dependent)               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                           Reserved                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

| Offset | Field | Size | Type | Notes |
|--------|-------|------|------|-------|
| 0 | Magic | 1 | `u8` | Constant `0xA1`. Receivers MUST discard control frames with any other value. Distinguishes control from data frames (`0xA0`). |
| 1 | Version | 1 | `u8` | `0x01`. Receivers SHOULD discard frames with unrecognized versions. |
| 2 | Frame Type | 1 | `u8` | `0x01` = FEEDBACK. Other values reserved. Receivers MUST discard unrecognized types without effect on the audio path. |
| 3 | Flags | 1 | `u8` | Reserved; must be `0` on transmit, ignored on receive. |
| 4 | Stream ID | 2 | `u16` BE | Identifies which audio stream this control frame refers to. Matches the Stream ID in the data-frame header. |
| 6 | Sequence | 2 | `u16` BE | Monotonically increasing per (stream, frame-type), wraps at 2^16. Lets the peer drop out-of-order or stale frames. |
| 8 | Value | 4 | `u32` BE | Frame-type-dependent. For FEEDBACK: Q16.16 samples per 1 ms. |
| 12 | Reserved | 4 | `u32` BE | Must be `0` on transmit, ignored on receive. |

### FEEDBACK frame semantics (Frame Type `0x01`)

The receiver observes the DAC's consumption rate — on Linux, via `snd_pcm_status_get_htstamp()` timestamping and `snd_pcm_delay()` tracking; on the MCU tier, via equivalent USB-host instrumentation — and emits this rate as a Q16.16 samples-per-1ms value. The format is identical to the UAC2 HS async feedback-endpoint format (4-byte Q16.16, samples-per-frame).

Nominal reference values:

| Stream rate | Q16.16 samples/ms | Hex |
|---|---:|---|
| 44.1 kHz | 44.100 | `0x002C199A` |
| 48 kHz | 48.000 | `0x00300000` |
| 88.2 kHz | 88.200 | `0x00583333` |
| 96 kHz | 96.000 | `0x00600000` |
| 176.4 kHz | 176.400 | `0x00B06666` |
| 192 kHz | 192.000 | `0x00C00000` |

Update cadence: SHOULD emit at 20–50 Hz. Lower cadence is allowed but widens the buffer-fill band the receiver must tolerate; higher cadence wastes network capacity for no controller-stability benefit.

Talker handling: treat the latest valid FEEDBACK `Value` as the current rate target. Maintain a fractional sample accumulator. Each outgoing data frame's `payload_count` is the integer part of the accumulator; the fractional residual carries. Data-frame cadence is unchanged — **payload size, not cadence, absorbs drift.** Talkers SHOULD clamp the accepted rate to a safety band (e.g., ±1000 ppm of the nominal stream rate) and SHOULD revert to nominal if no FEEDBACK arrives for several seconds.

Startup: the receiver SHOULD emit its first FEEDBACK frame within 100 ms of beginning playback so the talker doesn't run free for long.

Loss tolerance: FEEDBACK is advisory, not authoritative. A single dropped frame is harmless; the talker simply uses the previous value until the next one arrives. Implementations MUST NOT retransmit FEEDBACK frames.

### Frame size

Ethernet header (14 B) + AoE-C header (16 B) = 30 B, which the MAC layer pads to the 60-byte Ethernet minimum before the 4-byte FCS.

## Stream lifetime

Streams are created via the control plane (out of scope for this document; see [`design.md`](design.md) M6+ for AVDECC / mDNS-SD discovery). At the wire-format level:

- The first packet of a stream SHOULD have sequence number `0`, but receivers MUST accept any starting sequence number.
- Receivers track the highest sequence number seen per stream and detect loss via gaps.
- A talker MAY set the `discontinuity` flag on the first packet after any interruption.
- Stream teardown is out-of-band (control plane); in the absence of a teardown signal, receivers SHOULD treat silence for more than 500 ms as a stream stall and reset jitter buffer state on the next packet with `discontinuity` set.

## Forward compatibility

Implementations SHOULD:

- Reject any frame with Magic ≠ `0xA0`.
- Reject any frame with Version ≠ `0x01` (until a versioning negotiation protocol is defined).
- Reject any frame with an unrecognized Format code.
- Ignore reserved bits in Flags.

Future versions may redefine reserved fields; implementations MUST NOT assume reserved values are always zero on the wire.

## Diagnostic header example

```
Bytes (hex, space-separated for clarity):
A0 01 00 01 00 00 00 2A 00 00 00 00 02 11 06 01
│  │  │     │           │           │  │  │  │
│  │  │     │           │           │  │  │  └─ flags: last-in-group
│  │  │     │           │           │  │  └──── payload count: 6 samples/ch
│  │  │     │           │           │  └─────── format: 0x11 (PCM s24le-3)
│  │  │     │           │           └────────── channels: 2
│  │  │     │           └────────────────────── presentation time: 0
│  │  │     └────────────────────────────────── sequence: 42
│  │  └──────────────────────────────────────── stream ID: 1
│  └─────────────────────────────────────────── version: 1
└────────────────────────────────────────────── magic: 0xA0
```

Followed by 36 bytes of PCM payload (2 channels × 3 bytes × 6 samples).

## Diagnostic control frame example

A FEEDBACK frame advertising the DAC's current rate as 48.0000 samples/ms:

```
Bytes (hex, space-separated for clarity):
A1 01 01 00 00 01 03 E8 00 30 00 00 00 00 00 00
│  │  │  │  │     │     │           │
│  │  │  │  │     │     │           └─ reserved: 0
│  │  │  │  │     │     └───────────── value (Q16.16): 0x00300000 = 48.000 s/ms
│  │  │  │  │     └─────────────────── sequence: 1000
│  │  │  │  └───────────────────────── stream ID: 1
│  │  │  └──────────────────────────── flags: 0
│  │  └─────────────────────────────── frame type: 0x01 FEEDBACK
│  └────────────────────────────────── version: 1
└───────────────────────────────────── magic: 0xA1
```

On the wire: 14-byte Ethernet header + these 16 bytes + 30 bytes of MAC padding + 4-byte FCS = 64 bytes total.

## mDNS-SD discovery (M7 Phase A)

Out-of-band to the wire protocol but part of the control surface. Receivers publish themselves on the local network with the service type `_aoether._udp`, a port (meaningful for Mode 3; informational for Mode 1 / Mode 2), and TXT records describing one concrete configuration.

TXT schema is documented in [`recipe-discovery.md`](recipe-discovery.md) — `ver`, `role`, `transport`, `format`, `channels`, `rate`, `iface`, `dac`, `port`. Schema-breaking changes bump `ver`. Multiple capabilities per receiver are expressed via AVDECC (M7 Phase B), not mDNS.
