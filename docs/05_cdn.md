# CDN — Content Delivery Networks

## The Problem Without a CDN

Imagine your video platform's servers are in Mumbai. A user in New York watches a video. Every video segment travels:

```
New York user → Atlantic Ocean → Europe → Middle East → India → Mumbai server
               → Mumbai server → Middle East → Europe → Atlantic Ocean → New York
```

Round-trip time: **~250ms**. For a 6-second segment, that's fine once. But every segment, every viewer, all hitting your one Mumbai server?

**10,000 concurrent viewers, each downloading 3 MB every 6 seconds:**
```
10,000 × 3 MB / 6s = 5,000 MB/s = 5 GB/s of outbound bandwidth
```

No single server handles 5 GB/s. And even if it did, users in New York would have 250ms latency per request, causing buffering.

A **CDN** (Content Delivery Network) solves both problems: scale and geography.

---

## What Is a CDN?

A CDN is a global network of servers (called **edge nodes** or **Points of Presence**) placed in data centers around the world. When a user requests a video segment:

1. They get routed to the *nearest* CDN edge node
2. That edge node serves the content from its local cache
3. If not cached, it fetches from the origin (your server) and caches it
4. All future requests from that region get served locally

```
Without CDN:                          With CDN:
User → [ocean] → Your server          User → nearby CDN edge → cached content
                                       (New York user hits New York edge node)
```

---

## Points of Presence (PoP)

A **PoP** (Point of Presence) is a CDN data center location. Major CDN providers have hundreds:

```
Cloudflare: 300+ PoPs worldwide
Akamai:     4,000+ PoPs (the most distributed)
Fastly:     90+ PoPs

Example PoP locations for India:
  Mumbai, Delhi, Bangalore, Chennai, Hyderabad, Kolkata
  → A user anywhere in India reaches one of these within ~5–20ms
```

When Akamai says they're "within 50ms of 95% of the world's internet users," this is what that means — their sheer number of PoPs means almost no one is far from one.

---

## How Caching Works

Each CDN edge node is essentially a giant cache. When a request comes in:

```
User in Tokyo: GET /videos/movie123/720p/segment047.ts

CDN Tokyo edge:
├── Is segment047.ts in my cache? 
│     YES → serve immediately (cache HIT)
│     NO  → fetch from origin, store it, serve it (cache MISS)
```

**Cache HIT:** Response time = milliseconds (serving from local SSD)
**Cache MISS:** Response time = origin round trip + segment download

For popular content, nearly all requests are cache HITs after the first viewer fetches it. CDNs are often described as "absorbing 99% of traffic" from the origin.

---

## TTL — Time to Live

Every cached item has a **TTL** (Time to Live) — how long the CDN stores it before considering it stale and re-fetching from origin.

Set via HTTP response headers:
```
Cache-Control: max-age=31536000, immutable
             → Keep for 1 year, never check for updates (for video segments)

Cache-Control: max-age=60
             → Keep for 60 seconds (for live manifests)

Cache-Control: no-store
             → Never cache (for license requests, auth)
```

**Why different TTLs for different content?**

| Content | TTL | Reasoning |
|---|---|---|
| Video segments (.ts/.mp4) | 1 year | The filename is content-addressed (hash in name). If content changes, filename changes. Can cache forever. |
| Master manifest | 5 minutes | Might change if a new rendition is added |
| Live manifest (.m3u8) | 1–2 seconds | New segments appear constantly |
| DRM licenses | 0 (no-store) | Must always go to auth server |
| Thumbnails | 7 days | Rarely updated |

---

## Origin and Origin Shield

**Origin** = your actual server or object storage (S3) where the master copy of content lives. The CDN fetches from origin on cache misses.

**Problem:** If you have 500 CDN edge nodes worldwide and a popular video gets a cache miss simultaneously at 200 of them (e.g., right when a movie releases), all 200 send requests to your origin at the same moment. This **thundering herd** can overwhelm your origin server.

**Origin Shield** is an extra layer — a single, well-connected CDN node that acts as the proxy between all edge nodes and your origin:

```
Without Origin Shield:
500 CDN edges → [200 simultaneous cache misses] → 200 requests → your origin

With Origin Shield:
500 CDN edges → [200 simultaneous cache misses] → Origin Shield
                                                     (shield already has it or fetches once)
                                                     → 1 request → your origin
```

The origin shield collapses hundreds of simultaneous origin requests into one. It's usually in a single region close to your origin.

---

## Push CDN vs Pull CDN

**Pull CDN (most common for VOD):**
- CDN fetches content from origin *on demand* when the first user requests it
- Content "pulled" into cache by user demand
- Simple: just point the CDN at your origin URL, done

```
First user requests /segment001.ts:
  CDN: miss → fetch from S3 → cache → serve
  
Second user requests /segment001.ts:
  CDN: hit → serve immediately
```

**Push CDN (used for live streaming):**
- Your transcoding server proactively *pushes* new content to the CDN as it's created
- CDN doesn't wait for a user to request it
- Critical for live streaming: new segments must be at the edge *before* viewers request them, to avoid latency

```
Live stream transcoder:
  Creates segment043.ts at t=1000ms
  Immediately pushes to CDN origin (HTTP PUT/POST)
  CDN propagates to edges
  
Viewers request segment043.ts at t=1100ms:
  CDN: hit → serve immediately (already there)
```

If you used pull CDN for live, the first request for a new segment would cause an origin fetch, adding hundreds of ms of latency.

---

## CDN for Live vs VOD

| Aspect | VOD | Live |
|---|---|---|
| Cache model | Pull | Push |
| Manifest TTL | Minutes | 1–2 seconds |
| Segment TTL | 1 year | Minutes (CDN purges after broadcast ends) |
| Segment availability | All segments always available | Only recent segments exist |
| Thundering herd risk | On release day | Every few seconds (new segments) |
| Chunked transfer | Not needed | Essential (partial segments) |

**Thundering herd for live:** When a new segment is published, *all* viewers request it simultaneously. With 1 million viewers, that's 1M requests in ~1 second for the same segment. A push CDN handles this because the content is cached before the requests arrive. A pull CDN would collapse.

---

## Cache Invalidation — Clearing Stale Content

Sometimes you need to remove content from CDN cache before its TTL expires. Examples:
- A video was found to violate terms of service → must remove immediately
- A live stream manifest URL changed
- A transcoding error produced corrupt segments

**CDN purge:** An API call to the CDN to delete specific URLs from all edge caches immediately.

```
POST /purge
{
  "urls": ["https://cdn.example.com/videos/movie123/master.m3u8"]
}

CDN: invalidates this URL at all 500+ edge nodes within seconds
```

This is expensive to do at scale (purging millions of URLs). Good URL design — content-addressed filenames that change when content changes — reduces the need for purges.

---

## Signed URLs — Preventing Unauthorized Access

Without protection, anyone who knows the CDN URL can download your content for free. **Signed URLs** add authentication:

```
Normal URL (anyone can access):
https://cdn.example.com/movie123/720p/segment001.ts

Signed URL (expires, tied to a user session):
https://cdn.example.com/movie123/720p/segment001.ts
  ?Expires=1716825600
  &Key-Pair-Id=ABCDEF123456
  &Signature=hmac_of(url + expiry + secret_key)
```

The CDN validates the signature before serving. If the URL was shared, it expires within minutes. If the signature doesn't match, the CDN returns 403 Forbidden.

This is how premium content is protected at the CDN layer, before even getting to DRM (see `10_drm.md`).

---

## Real CDN Providers

### Cloudflare
- Most popular for general web; excellent anycast network
- 300+ PoPs, strong DDoS protection
- Limited enterprise video features vs Akamai/Fastly

### Akamai
- The original CDN, since 1998
- 4,000+ PoPs — the most distributed by far
- Dominates media/streaming (Netflix, Apple, Disney+)
- Expensive; enterprise-focused

### Fastly
- Developer-friendly, fast cache purge (milliseconds vs seconds on others)
- Supports LL-HLS properly with chunked transfer
- Good for streaming platforms that need LL-HLS

### AWS CloudFront
- Tight integration with S3 (your origin is already on AWS)
- Reasonable cost, decent PoP count
- Easy to start with if already on AWS

For a new platform: **CloudFront** if on AWS, **Fastly** if LL-HLS is a priority, **Akamai** when at Netflix-scale.
