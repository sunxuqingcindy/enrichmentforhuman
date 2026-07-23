# Enrichment for Human — test shop

A single static page used to test the
[Quora Conversions API server-side GTM template](https://github.com/quora/quora-capi-tag)
end-to-end. Served by GitHub Pages at https://shop.enrichmentforhuman.com.

Flow under test:

1. Land on the page with `?qclid=<test click id>` (simulating a Quora ad click).
2. The Quora pixel stores the qclid in the first-party `quora_qclid` cookie.
3. "Buy now" pushes a GA4-style `purchase` event to the dataLayer.
4. The web GTM container's GA4 tag sends it to the sGTM server at
   `data.enrichmentforhuman.com`.
5. The Quora CAPI tag on the server reads the event + cookie and POSTs the
   conversion to `api.quora.com/ads/v0/conversion`.

Configuration (web GTM container id, Quora pixel id) is set in the CONFIG
block at the top of `index.html`.

Not a real shop. Nothing is sold, shipped, or enriched.
