# Video Streaming Platform — Documentation Index

This documentation covers the complete design of a video streaming platform supporting VOD, live streaming, and video conferencing. The explainer documents assume zero prior knowledge — every term, protocol, and abbreviation is explained from first principles.

---

## Reading Order

Start with the main design to get the big picture, then read the explainers in any order as you encounter unfamiliar terms.

---

## Documents

### [00 — System Design](./00_system_design.md)
The complete end-to-end architecture. Three pipelines (VOD, Live, Conference), CDN strategy, server roles, client platforms, ABR, DRM, and monitoring. **Start here.**

---

### Explainers — What Every Term Means

| Document | Covers |
|---|---|
| [01 — Video Fundamentals](./01_video_fundamentals.md) | What is a video, resolution (1080p, 4K), frame rate (FPS), bitrate (Mbps/Kbps), codecs (H.264, H.265, AV1, AAC), GOP, keyframes, container formats (MP4, TS) |
| [02 — Streaming Protocols](./02_streaming_protocols.md) | RTMP, SRT, HLS, DASH, LL-HLS, CMAF, WebVTT, manifests, segments, `.m3u8`, `.mpd` |
| [03 — Adaptive Bitrate](./03_adaptive_bitrate.md) | ABR, renditions, the quality-switch loop, BOLA algorithm, pre-buffering, startup sequence, language switching |
| [04 — Networking Basics](./04_networking_basics.md) | IP addresses, TCP vs UDP, HTTP/HTTPS, HTTP/2, DNS, NAT, symmetric NAT, anycast, WebSocket, chunked transfer encoding, ports |
| [05 — CDN](./05_cdn.md) | What a CDN is, Points of Presence (PoP), caching, TTL, origin, origin shield, cache HIT/MISS, push vs pull CDN, signed URLs, Cloudflare/Akamai/Fastly/CloudFront |
| [06 — WebRTC](./06_webrtc.md) | getUserMedia, RTCPeerConnection, SDP (offer/answer), ICE candidates, STUN, TURN, DTLS-SRTP, RTP/RTCP, full connection setup walkthrough |
| [07 — Conferencing Architecture](./07_conferencing_architecture.md) | P2P mesh vs MCU vs SFU, simulcast, SVC, jitter buffer, packet loss concealment (PLC), audio/video sync, NTP, LiveKit/mediasoup/Janus, recording |
| [08 — Server Infrastructure](./08_server_infrastructure.md) | Object Storage (S3), transcoding, FFmpeg, GPU encoding (NVENC), job queues, Kafka, SQS, pub/sub, load balancers, stateless vs stateful, auto-scaling, TUS protocol, API Gateway |
| [09 — Client Players](./09_client_players.md) | MSE (Media Source Extensions), HLS.js, Shaka Player, ExoPlayer/Media3 (Android), AVPlayer (iOS), Service Workers, Electron, Smart TV support |
| [10 — DRM](./10_drm.md) | What DRM is and why it exists, CDM (Content Decryption Module), Widevine, FairPlay, PlayReady, CENC, license request flow, DRM providers (EZDRM, Axinom), signed URLs vs DRM |
| [11 — Monitoring and QoE](./11_monitoring_and_qoe.md) | QoE vs QoS, rebuffering ratio, video startup time, average bitrate, telemetry, analytics pipeline, Kafka, ClickHouse, Druid, Grafana, NTP, synthetic monitoring |

---

## Quick Glossary

| Term | Meaning | Where Explained |
|---|---|---|
| ABR | Adaptive Bitrate — automatic quality switching | doc 03 |
| AV1 | Modern open-source video codec | doc 01 |
| AVPlayer | Apple's native media player (iOS/macOS) | doc 09 |
| BOLA | ABR algorithm used by Shaka Player | doc 03 |
| CDM | Content Decryption Module — DRM sandbox in browser | doc 10 |
| CDN | Content Delivery Network | doc 05 |
| CENC | Common Encryption — one encrypted file for all DRM | doc 10 |
| CMAF | Common Media Application Format — unified HLS+DASH segments | doc 02 |
| DASH | Dynamic Adaptive Streaming over HTTP | doc 02 |
| DRM | Digital Rights Management | doc 10 |
| DTLS | Datagram TLS — WebRTC encryption negotiation | doc 06 |
| ExoPlayer | Android's open-source video player | doc 09 |
| FFmpeg | Open-source video processing toolkit | doc 08 |
| FairPlay | Apple's DRM system | doc 10 |
| FPS | Frames Per Second | doc 01 |
| GeoDNS | DNS that returns different IPs by geography | doc 04 |
| GOP | Group of Pictures — frames between two keyframes | doc 01 |
| GPU | Graphics Processing Unit — used for fast transcoding | doc 08 |
| H.264 | Most compatible video codec | doc 01 |
| H.265 / HEVC | Better compression than H.264 | doc 01 |
| HLS | HTTP Live Streaming — Apple's streaming protocol | doc 02 |
| HLS.js | Open-source browser HLS player | doc 09 |
| HTTP/2 | Faster version of HTTP with multiplexing | doc 04 |
| ICE | Interactive Connectivity Establishment — WebRTC path finding | doc 06 |
| I-frame | Keyframe — full video frame, independently decodable | doc 01 |
| Jitter Buffer | Smooths out uneven packet arrival timing | doc 07 |
| Kafka | High-throughput distributed message queue | doc 08 |
| Keyframe | Full frame that doesn't depend on other frames | doc 01 |
| LL-HLS | Low Latency HLS — partial segments, 1–2s latency | doc 02 |
| LiveKit | Open-source SFU framework | doc 07 |
| MCU | Multipoint Control Unit — server mixes video streams | doc 07 |
| MSE | Media Source Extensions — browser API for custom players | doc 09 |
| NAT | Network Address Translation — how home routers share one IP | doc 04 |
| NVENC | NVIDIA's GPU video encoding hardware | doc 08 |
| NTP | Network Time Protocol — clock synchronization | doc 11 |
| Opus | Audio codec used in WebRTC | doc 01 |
| Origin | Your server/S3 where master copies live | doc 05 |
| Origin Shield | Single proxy layer protecting origin from CDN stampede | doc 05 |
| PLC | Packet Loss Concealment — synthetic audio for lost packets | doc 07 |
| PlayReady | Microsoft's DRM system | doc 10 |
| PoP | Point of Presence — a CDN data center location | doc 05 |
| QoE | Quality of Experience — viewer-side metrics | doc 11 |
| QoS | Quality of Service — server-side metrics | doc 11 |
| RTP | Real-time Transport Protocol — carries WebRTC media | doc 06 |
| RTMP | Real-Time Messaging Protocol — live stream ingest | doc 02 |
| S3 | Amazon Simple Storage Service — object storage | doc 08 |
| SDP | Session Description Protocol — WebRTC capability exchange | doc 06 |
| SFU | Selective Forwarding Unit — forwards streams, doesn't mix | doc 07 |
| Shaka Player | Google's open-source HLS+DASH player | doc 09 |
| Simulcast | Sending multiple quality layers simultaneously | doc 07 |
| SQS | Amazon Simple Queue Service | doc 08 |
| SRT | Secure Reliable Transport — modern live ingest protocol | doc 02 |
| SRTP | Secure RTP — encrypted WebRTC media | doc 06 |
| STUN | Session Traversal Utilities for NAT — discovers public IP | doc 06 |
| SVC | Scalable Video Coding — layered compression | doc 07 |
| TCP | Transmission Control Protocol — reliable, ordered delivery | doc 04 |
| TTL | Time to Live — cache expiration time | doc 05 |
| TUS | Resumable upload protocol | doc 08 |
| TURN | Traversal Using Relays — media relay for blocked connections | doc 06 |
| UDP | User Datagram Protocol — fast, unreliable delivery | doc 04 |
| VOD | Video on Demand — pre-recorded video | doc 00 |
| VP9 | Google's video codec (predecessor to AV1) | doc 01 |
| WebRTC | Web Real-Time Communication — browser video calling | doc 06 |
| WebSocket | Persistent two-way HTTP connection | doc 04 |
| WebVTT | Subtitle/caption file format | doc 02 |
| Widevine | Google's DRM system (Chrome, Android) | doc 10 |
