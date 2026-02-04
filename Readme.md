# CDN Performance Demo using Cloudflare + Vercel

> Hands-on CDN performance showcase with Cloudflare caching static assets from a Vercel origin for global speed.

## Overview (What & Why)
This project is a practical demonstration of a Content Delivery Network (CDN). The goal is to show how high-quality static images can be served worldwide at low latency through Cloudflare CDN while the origin server is hosted on Vercel. The focus is on CDN performance, cache behavior, and real-world deployment clarity.

**At a glance:** Cloudflare edge caching + Vercel origin + static assets -> lower latency, reduced origin load, better user experience.

## Project Focus (Goals)
- Understand real CDN behavior
- Observe cache HIT / MISS
- Showcase global performance improvement

## Tech Stack (Keywords)
- Frontend: HTML / CSS / JavaScript
- Hosting (Origin Server): Vercel
- CDN & Security Layer: Cloudflare
- Testing Tools: Chrome DevTools, Lighthouse, WebPageTest

## Architecture (Simple Flow)
```
User
  -> Cloudflare Edge Server (CDN + Cache)
      -> Vercel Origin Server (Website & Images)
```
- If content exists in Cloudflare cache -> served directly from the edge
- If content is not cached -> fetched from Vercel and then cached

## Why Cloudflare? (Benefits)
- Cloudflare is used here because:
  - It provides a globally distributed CDN
  - It caches static assets (images, CSS, JS) at edge locations
  - It offers production-level features on the free tier
  - Caching behavior is easy to inspect through response headers

## Why Vercel? (Origin Choice)
- Simple deployment
- Fast origin hosting
- Production-like environment
- Easy integration with Cloudflare
- Here, Vercel acts as the origin server and Cloudflare is the public CDN layer.

## CDN Implementation Details
### Cached Content
- Images (high quality originals)
- CSS files
- JavaScript files
- Fonts

### Non-Cached Content
- Dynamic pages
- User-specific or API responses (if any)

Caching decisions are intentional to:
- Improve performance
- Avoid incorrect caching

## How CDN Usage is Verified (Proof)
### Browser Headers
- Chrome DevTools -> Network tab -> Image request headers:
  - server: cloudflare
  - cf-cache-status: HIT / MISS
- MISS: First request, fetched from origin
- HIT: Subsequent requests, served from the CDN edge
- These headers provide live proof that the CDN is working correctly.

## Performance Testing (Validation)
- Testing from multiple geographic locations
- Consistent load times with the CDN
- Reduced load on the origin server

## Key Learnings (Insights)
- Simply turning a CDN "ON" is not enough
- Cache behavior must be observed and explained
- High-quality images can be served efficiently via CDN
- Cloudflare + Vercel is a realistic production-style setup

## Conclusion (Takeaway)
This project is not just about deploying a website; it is about understanding and demonstrating CDN concepts in practice. Caching, performance, and global delivery are intentionally designed and verified.

## SEO Keywords (for discoverability)
- Cloudflare CDN performance demo
- Vercel origin with Cloudflare edge
- CDN cache HIT vs MISS explained
- Static asset caching best practices
- Global latency reduction using CDN
