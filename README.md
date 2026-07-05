# CLUTCH Quotient (CQ)

> AI + Computer Vision tennis coaching platform that turns subjective pressure-performance into an objective, measurable score. The only system that merges coaching methodology with a full AI engineering stack.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![YOLOv10](https://img.shields.io/badge/YOLOv10-00FFFF?style=flat-square&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=next.js&logoColor=white)
![ElevenLabs](https://img.shields.io/badge/ElevenLabs-000000?style=flat-square&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)

---

## The Problem

Every competitive tennis player has the same gap: fine in practice, gone when it matters. Today, assessing a player's mental/pressure game is entirely self-reported and subjective. There is no objective way to measure how a player performs under pressure using real match footage.

## The Solution

CLUTCH Quotient is a 4-layer AI engine that processes uploaded match footage and returns an objective pressure-performance score, then delivers personalised coaching back to the player through AI-generated voice.

---

## The 4-Layer AI Engine

```
Layer 1: Computer Vision
    YOLOv10 (player/ball tracking)
    ByteTrack (multi-object tracking)
    BlazePose (body pose estimation)
         |
Layer 2: Performance Scoring
    Maps CV output to the CQ model
    3D scoring: X (The Person) | Y (The Player) | Z (The Pressure)
    10 skills per axis, 30 total, scored -5 to +5
         |
Layer 3: Coaching Intelligence
    Anthropic API (Claude) for coaching report generation
    FAISS / Pinecone for retrieval-augmented generation
    TRUST Framework mapping (methodology IP)
         |
Layer 4: Voice Delivery
    ElevenLabs (text-to-speech coaching)
    Vapi (voice interface)
    Whisper (transcription)
```

---

## The CQ Model

The Clutch Quotient is a 3-axis diagnostic:

| Axis | Dimension | What It Measures |
|------|-----------|-----------------|
| **X** | The Person | Resilience, composure, outcome detachment |
| **Y** | The Player | Tactical clarity, pattern discipline, target selection |
| **Z** | The Pressure | Closing-out ability, self-generated pressure management |

**CQ Score** = Average of three axis scores (e.g., CQ: 4.2)
**Goal State** = "The Clutch Box" (+3 on all axes)

The result page branches on the **lowest-scoring axis**, not the overall CQ, ensuring players get the most actionable feedback first.

---

## Platform Architecture

```
Frontend: Next.js (App Router) + Tailwind CSS
Backend: FastAPI (Python)
Database: Supabase + PostgreSQL
Compute: AWS + RunPod GPU (inference)
Video: Mux (hosting/delivery)
```

---

## Stakeholders

- **Mark Jeffery** (Founder): British Army Officer, Wimbledon player, stroke survivor. Creator of the TRUST framework and CQ model.
- **Vlado Platenik** (Grand Slam Singles Coach): Coached Elena Rybakina. Singles academy content lead.
- **Dan Kiernan** (Grand Slam Doubles Coach): Coached Dabrowski and Routliffe to World No.1. Doubles academy content lead.

---

## Status

Currently in Beta development. Targeting launch at the WTA/ATP Finals (November 2026).

**Built by [Aakash Arora](https://github.com/aakasharora15)**
