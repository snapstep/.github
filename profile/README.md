<div align="center">

# SnapStep

**AI-powered visual assistant for household repairs and DIY tasks**

Take a photo of your problem → get a personalized step-by-step repair guide in under 10 seconds — with AR overlay, safety warnings, tool detection, and marketplace integration.

[![Flutter](https://img.shields.io/badge/Flutter-3.9+-02569B?logo=flutter)](https://flutter.dev)
[![Go](https://img.shields.io/badge/Go-1.25+-00ADD8?logo=go)](https://golang.org)
[![AI](https://img.shields.io/badge/Gemini-2.5%20Flash-4285F4?logo=google)](https://ai.google.dev)

</div>

---

## Screenshots

<div align="center">

| Home | Tools Hub | Verification | Interactive Mode |
|:----:|:---------:|:------------:|:----------------:|
| ![Home](docs/screenshots/01_home.png) | ![Tools](docs/screenshots/02_tools.png) | ![Verification](docs/screenshots/03_verification.png) | ![Interactive](docs/screenshots/04_interactive.png) |
| Camera · Gallery · Voice input | Maintenance Journal · Toolbox | AI confidence score · Problem detection | Step-by-step progress + AR Live Mode |

</div>

---

## Features

| Category | Feature |
|----------|---------|
| **AI Analysis** | Gemini AI analyzes photos, detects problem category, generates 4–15 step instructions with safety warnings, tool requirements, and difficulty rating |
| **8 Specialized Prompts** | Category detection · main analysis · step breakdown · problem verification · live capture · clarification questions · plan regeneration · step verification |
| **7 Problem Categories** | `home_repair` · `automotive` · `electronics` · `plants` · `food_cooking` · `documents` · `other` — each with a specialized prompt |
| **2-Model Strategy** | Gemini 2.5 Flash for fast analysis · Gemini 3.0 Flash Preview (thinking model) for complex reasoning |
| **Interactive Step Viewer** | Step cards with progress tracking, tips, and safety warnings |
| **AR Live Mode** | Real-time camera feed with instruction overlay, object detection, and AI progress verification |
| **AI Step Breakdown** | One tap to decompose any step into 5–10 micro-steps using a thinking model |
| **Clarification Flow** | AI asks 3–5 follow-up questions, then regenerates the full plan with better accuracy |
| **Capture & Check** | Photo mid-repair → AI confirms if the step is completed correctly |
| **Digital Toolbox** | Manage your tools; AI considers them in every analysis and suggests alternatives |
| **Smart Shopping Cart** | Auto-detected parts searched across Rozetka, Epicentr, and OLX with price comparison |
| **Maintenance Journal** | Recurring maintenance tasks with intervals, status tracking, and completion photos |
| **Quick Verification** | Lightweight AI check before full analysis with confidence score (0–1.0) |
| **Voice Input** | Speech-to-Text feeds into AI alongside the photo |
| **Safety & Expert Detection** | Risk levels (`critical` / `high` / `medium` / `low`), honest "call a professional" flags |
| **Subscription System** | Free tier · monthly/yearly plans · analysis packs with middleware-level quota management |
| **Firebase Auth** | Google Sign-In and Apple Sign-In |
| **Localization** | Full English and Ukrainian support |
| **Design System** | SnapStep IDS: dark theme · glass morphism · custom typography and spacing |

---

## License

Proprietary — All rights reserved

## Contact

**Email:** snapstep@gmail.com

---

<div align="center">Made with care by the SnapStep Team</div>
