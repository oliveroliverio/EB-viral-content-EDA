# Project Brief: Rage-Bait Video Analysis & Response Engine

## Overview
This project aims to analyze viral “rage-bait” short-form videos (TikTok, Reels, Shorts) and design an automated system that identifies cliffhanger-based engagement manipulation, then generates satisfying narrative closures as response content. The goal is to explore whether emotionally complete storytelling outperforms rage-driven engagement while enabling monetizable automation workflows.

---

## Problem Statement

Short-form platforms are saturated with rage-bait content designed to provoke anger and maximize watch-time through unresolved narratives. These videos exploit emotional tension but offer no narrative payoff, creating viewer frustration and fatigue.

This project investigates:
- What structural patterns define viral rage-bait videos?
- Can we algorithmically detect them?
- Can AI-generated “resolution content” outperform or rival the original in engagement?
- Can this process be automated end-to-end using modern ML + workflow tooling?

---

## Project Objectives

1. Collect and analyze viral rage-bait videos at scale.
2. Extract narrative structure and emotional triggers.
3. Build a dataset of “cliffhanger vs resolution” content pairs.
4. Prototype an AI-driven system that generates satisfying endings.
5. Evaluate engagement metrics against original content.

---

## Core Research Questions

- What narrative features correlate most with virality?
- Do viewers engage longer with resolved stories vs unresolved ones?
- Can emotional closure outperform outrage in retention and sharing?
- What stylistic patterns recur across high-performing rage-bait content?

---

## Recommended Folder Structure

```
ragebait-analysis/
│
├── data/
│   ├── raw/                 # Raw scraped video metadata & captions
│   ├── transcripts/         # Speech-to-text outputs
│   ├── labeled/             # Human- or AI-labeled rage indicators
│   └── metrics/             # Engagement stats (likes, shares, comments)
│
├── notebooks/
│   ├── 01_exploration.ipynb
│   ├── 02_cliffhanger_detection.ipynb
│   ├── 03_engagement_analysis.ipynb
│   └── 04_response_generation.ipynb
│
├── models/
│   ├── summarization/
│   ├── sentiment/
│   └── response_generation/
│
├── outputs/
│   ├── scripts/
│   ├── audio/
│   └── rendered_videos/
│
├── workflows/
│   └── n8n_workflows.json
│
└── README.md
```

---

## Proposed Data Flow (Mermaid Diagram)

```mermaid
flowchart TD
    A[Social Media Scraper] --> B[Text & Metadata Extraction]
    B --> C[Cliffhanger Detection Model]
    C -->|Flagged Content| D[Summary Generator]
    D --> E[Resolution Generator]
    E --> F[Voice Synthesis]
    F --> G[Video Composer]
    G --> H[Publishing Queue]
    H --> I[Engagement Analytics]
    I --> C
```

---

## Tooling Stack

- **Data Collection:** yt-dlp, TikTok API wrappers, Playwright
- **Analysis:** Python, Pandas, spaCy, OpenAI API
- **Audio:** ElevenLabs / Azure TTS
- **Video:** FFmpeg, MoviePy
- **Automation:** n8n
- **Storage:** Local filesystem + SQLite
- **Visualization:** JupyterLab, Plotly

---

## Phase 1 Deliverables

- Dataset of 100–500 rage-bait videos
- Exploratory notebook with clustering & engagement metrics
- Proof-of-concept response generator
- Dashboard showing comparative performance

---

## Long-Term Vision

This system evolves into a “Narrative Correction Engine” capable of:
- Automatically resolving manipulative content
- Generating ethical, emotionally satisfying counter-media
- Powering tools for creators, journalists, and educators

---

*Prepared for exploratory research and prototyping.*
