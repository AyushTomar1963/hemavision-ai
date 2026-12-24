---
title: HemaVision API
emoji: 👁️
colorFrom: red
colorTo: gray
sdk: docker
app_port: 7860
pinned: false
short_description: Research prototype API for anaemia screening from eyelid photos
---

# HemaVision API

This Space runs the HemaVision backend from
[AyushTomar1963/hemavision-ai](https://github.com/AyushTomar1963/hemavision-ai).
It is a research prototype, not a medical device. Only a blood test can
diagnose or rule out anaemia.

Endpoints: `GET /health`, `GET /model`, `POST /check`, `POST /analyze`.
Interactive docs are at `/docs`.
