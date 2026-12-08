---
date: '1'
title: 'Rate Intelligence (RIQ)'
overline: 'Work · Pando.ai'
cover: './cover.png'
tech:
  - Node.js
  - Axios
  - Microservices
  - PostgreSQL
  - Caching
  - Carrier APIs
---

Pando.ai's real-time carrier rating and shipment-creation engine, which I architected end to end, from HLD/LLD to the FedEx, DHL and UPS integrations. A custom rate limiter and round-robin scheduler run parallel requests across 20+ carrier accounts. Together they raised API success to 99% and cut latency from 3 seconds to 300–400 ms.
