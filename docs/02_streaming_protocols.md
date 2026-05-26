# Streaming Protocols — How Video Travels Over the Internet

## The Core Problem

A 2-hour movie at 1080p is about 8 GB. You can't just send 8 GB to someone before they start watching. They want to press play and see video in 1–2 seconds.

The solution: **chunking**. Split the video into small pieces (segments), send them one at a time, and play them as they arrive. The player buffers a few seconds ahead and the experience feels seamless.

But *how* do you send those chunks? That's what streaming protocols define.

---

## RTMP — Real-Time Messaging Protocol

### What Is It?

RTMP was created by Macromedia (later Adobe) in the early 2000s for Flash video. It runs over **TCP** (see `04_networking_basics.md`) and is designed to push a continuous video stream from an encoder (like a camera setup) to a server.

Think of it as a fire hose: the broadcaster turns on the tap and video flows continuously to the ingest server.

### How It Works

```
Broadcaster's encoder (OBS, hardware encoder)
        │
        │  RTMP connection over TCP port 1935
        ▼
Ingest Server

The encoder continuously sends:
  - Video data (H.264 encoded)
  - Audio data (AAC encoded)
  - Timestamps for sync
  - Control messages
```

### Why Still Used?

Every streaming encoder in existence supports RTMP. OBS (the most popular streaming software), hardware encoders, cameras — they all speak RTMP. It became the universal "plug" for pushing live video to a server.

### Its Problems

- Built on TCP: if a packet is lost, TCP waits for retransmission. On a bad connection, this can cause the entire stream to freeze while TCP retries. Bad for live.
- No native encryption in early versions.
- Adobe deprecated it for *playback* in 2020 (Flash died), but it lives on for *ingest*.

---

## SRT — Secure Reliable Transport

### What Is It?

SRT is a modern open-source protocol (created by Haivision, 2017) designed to replace RTMP for professional live stream ingest. It runs over **UDP** instead of TCP.

### What Makes It Better Than RTMP?

UDP packets are "fire and forget" — if one gets lost, UDP doesn't automatically retry. SRT adds its own recovery layer on top of UDP:

```
Packet 1 → arrives ✓
Packet 2 → arrives ✓
Packet 3 → LOST
Packet 4 → arrives ✓

SRT: detects Packet 3 is missing, requests retransmission
     but ONLY if there's still time to use it before playback
     If too much time has passed, skip it rather than freezing everything
```

This is smarter than TCP: TCP would freeze the stream waiting for Packet 3 even if it's too late to matter. SRT decides "is this packet still useful?" before retrying.

### Summary

| Feature | RTMP | SRT |
|---|---|---|
| Transport | TCP | UDP (with smart recovery) |
| Latency | ~500ms | ~200ms |
| Bad network handling | Freezes | Skips unrecoverable packets |
| Encryption | Weak | Built-in AES-128/256 |
| Adoption | Universal (legacy) | Growing (professional) |

---

## HLS — HTTP Live Streaming

### What Is It?

HLS was created by Apple in 2009. It's now the dominant standard for streaming video on the internet, supported by every browser, phone, TV, and streaming device.

The key insight of HLS: **use regular HTTP** to serve video. This is revolutionary because HTTP is the protocol your browser uses for everything (loading web pages, images, etc.). This means:
- Works through any firewall (port 80/443)
- Can be cached by any CDN (designed for HTTP content)
- No special server software needed — a basic file server works

### How HLS Works — The Manifest + Segments Model

Instead of one continuous stream, HLS serves **small files**:

**Step 1: Transcoding creates segments**
```
original_video.mp4
    │
    ▼ Transcoding
    │
    ├── 720p/
    │     segment001.ts  (0–6 seconds of video)
    │     segment002.ts  (6–12 seconds)
    │     segment003.ts  (12–18 seconds)
    │     ...
    │     playlist.m3u8  (list of segments)
    │
    ├── 1080p/
    │     segment001.ts
    │     ...
    │     playlist.m3u8
    │
    └── master.m3u8      (lists all quality levels)
```

**Step 2: The player reads the manifest**

`master.m3u8` — the top-level manifest:
```
#EXTM3U
#EXT-X-VERSION:3

#EXT-X-STREAM-INF:BANDWIDTH=800000,RESOLUTION=640x360
360p/playlist.m3u8

#EXT-X-STREAM-INF:BANDWIDTH=2500000,RESOLUTION=1280x720
720p/playlist.m3u8

#EXT-X-STREAM-INF:BANDWIDTH=5000000,RESOLUTION=1920x1080
1080p/playlist.m3u8
```

`720p/playlist.m3u8` — the per-quality manifest:
```
#EXTM3U
#EXT-X-VERSION:3
#EXT-X-TARGETDURATION:6

#EXTINF:6.0,
segment001.ts

#EXTINF:6.0,
segment002.ts

#EXTINF:5.8,
segment003.ts

#EXT-X-ENDLIST   ← this line means it's VOD (not live)
```

**Step 3: The player requests segments**
```
Player: "I'll stream at 720p"
Player: GET /720p/segment001.ts → downloads, starts playing
Player: GET /720p/segment002.ts → downloads, buffers ahead
Player: GET /720p/segment003.ts → downloads, buffers ahead
(ABR decides to upgrade quality)
Player: GET /1080p/segment004.ts → switches seamlessly at next segment
```

**For live streams:** The `#EXT-X-ENDLIST` tag is absent. The playlist keeps growing. The player polls for an updated manifest every few seconds to discover new segments.

---

### HLS Segment Files

Segments are small `.ts` files (MPEG-2 Transport Stream container). Each is typically:
- **Duration:** 4–6 seconds for VOD, 1–2 seconds for live
- **Size at 720p:** ~1–3 MB per segment

The segment boundary must align with a **keyframe (I-frame)** — because a segment must be independently decodable (you can't start playing in the middle of a GOP).

---

### Multi-language and Subtitles in HLS

The master manifest can declare alternate audio tracks and subtitle tracks:
```
#EXT-X-MEDIA:TYPE=AUDIO,GROUP-ID="audio",LANGUAGE="en",NAME="English",DEFAULT=YES,URI="en/audio.m3u8"
#EXT-X-MEDIA:TYPE=AUDIO,GROUP-ID="audio",LANGUAGE="hi",NAME="Hindi",DEFAULT=NO,URI="hi/audio.m3u8"
#EXT-X-MEDIA:TYPE=SUBTITLES,GROUP-ID="subs",LANGUAGE="fr",NAME="French",URI="fr/subs.vtt"
```

The video stream is the same regardless of language. Only the audio stream changes. No rebuffering of video needed on language switch.

---

## DASH — Dynamic Adaptive Streaming over HTTP

### What Is It?

DASH (also called MPEG-DASH) is the international standard equivalent of HLS, developed by MPEG in 2012. It works almost identically to HLS — segments + manifest — but uses different file formats.

| | HLS | DASH |
|---|---|---|
| Manifest file | `.m3u8` (plain text) | `.mpd` (XML format) |
| Segment container | `.ts` or `.mp4` | `.mp4` (fragmented) |
| Created by | Apple | MPEG (industry standard) |
| Native support | iOS/Safari | Chrome, Android |

**Why do both exist?** Apple invented HLS and baked it into iOS/Safari. The rest of the industry standardized DASH. Modern platforms support both.

An `.mpd` file (Media Presentation Description) contains the same information as an `.m3u8` but in XML:
```xml
<MPD type="static" mediaPresentationDuration="PT2H">
  <AdaptationSet>
    <Representation id="720p" bandwidth="2500000" width="1280" height="720">
      <SegmentTemplate media="720p/seg$Number$.mp4" duration="6"/>
    </Representation>
    <Representation id="1080p" bandwidth="5000000" width="1920" height="1080">
      <SegmentTemplate media="1080p/seg$Number$.mp4" duration="6"/>
    </Representation>
  </AdaptationSet>
</MPD>
```

---

## LL-HLS — Low Latency HLS

### The Problem With Regular HLS for Live

Standard HLS achieves low latency by using shorter segments (1–2s). But there's still a delay: the client can't request a segment until it's fully written to disk. So even with 1-second segments, you add:
- 1s to encode the segment
- 1s for the segment to be pushed to CDN
- 1s for the client to request and download it

That's 3+ seconds just from the segment lifecycle. With 2-second segments you're looking at 6–18 seconds of latency.

**LL-HLS** (introduced by Apple in 2019) solves this with **partial segments**.

### How Partial Segments Work

Instead of waiting for the full 1-second segment, the server produces small "partial segments" every 200–500ms as encoding happens:

```
t=0ms:    Encoder starts a new 2-second segment
t=200ms:  First 200ms chunk is ready → immediately available for download
t=400ms:  Second 200ms chunk ready
t=600ms:  Third chunk ready
...
t=2000ms: Full 2-second segment complete

Client can start downloading at t=200ms instead of t=2000ms.
```

The client "sees" the content 1.8 seconds before the full segment would have been available.

**Manifest with partial segments:**
```
#EXT-X-PART:DURATION=0.2,URI="part001.ts"
#EXT-X-PART:DURATION=0.2,URI="part002.ts"
#EXT-X-PART:DURATION=0.2,URI="part003.ts"
...
#EXTINF:2.0,
segment001.ts   ← full segment when available
```

The player can play from partial segments or wait for the full segment. Combined with HTTP/2 Server Push (server proactively sends data to clients before they request it), total latency drops to 1–2 seconds.

---

## CMAF — Common Media Application Format

### What Is It?

CMAF is a standard format (by Apple and Microsoft, ratified by MPEG in 2018) that tries to unify HLS and DASH into a single set of media files.

**The problem before CMAF:**
```
Same video needs:
├── HLS package:  .ts segments + .m3u8 manifests (for Apple devices)
└── DASH package: .mp4 segments + .mpd manifests (for Android/Chrome)

→ You're storing and serving 2 copies of all segments
```

**With CMAF:**
```
CMAF segments (.mp4 / .m4s) — ONE set of segments
├── HLS manifest (.m3u8) pointing to those segments
└── DASH manifest (.mpd) pointing to those same segments

→ One set of segment files, two manifests
```

**CMAF also enables chunked transfer** — segments can be served to clients in small chunks as they're being written, rather than waiting for the full segment. This is how LL-HLS achieves its partial segment delivery at the CDN layer.

---

## WebVTT — Web Video Text Tracks

### What Is It?

WebVTT (Web Video Text Tracks) is the standard format for subtitles and captions on the web.

**Example `.vtt` file:**
```
WEBVTT

00:00:01.000 --> 00:00:04.000
This is the first subtitle.

00:00:05.500 --> 00:00:09.000
The second subtitle appears here.

00:00:10.000 --> 00:00:13.000
मुझे हिंदी में सबटाइटल भी चाहिए।
```

In HLS/DASH, subtitle tracks are separate `.vtt` files, downloaded by the player alongside video/audio segments. Switching subtitle language just changes which `.vtt` files the player fetches — no video interruption.

---

## Protocol Summary

| Protocol | Used For | Transport | Latency |
|---|---|---|---|
| RTMP | Live stream ingest (broadcaster → server) | TCP | ~500ms |
| SRT | Live stream ingest (professional) | UDP | ~200ms |
| HLS | VOD + live playback | HTTP (TCP) | 6–30s regular, 1–2s LL-HLS |
| DASH | VOD + live playback | HTTP (TCP) | Similar to HLS |
| LL-HLS | Low-latency live playback | HTTP (TCP+partial segments) | 1–2s |
| CMAF | Unified segment format for HLS+DASH | HTTP | 1–2s with chunked transfer |
| WebRTC | Video conferencing | UDP | 50–150ms |
