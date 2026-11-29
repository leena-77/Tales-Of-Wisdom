# Tales of Wisdom — FYP Engineering Architecture Dashboard

> **Final Year Project (FYP) 2026–2027**  
> **Project Name:** Tales of Wisdom  
> **Student Developers:** Aleena Memon (2380107) & Rauf Shahid (2380131)  
> **Project Supervisor:** Laviza Asif  
> **Current Audited Progress:** **42.0% Baseline** (12 of 27 Deliverables Verified for FYP-1)  
> **Final-Term Milestone Target (FYP-1):** 50.0% Benchmark (Current 42.0% • Only 8.0% to Goal)  

---

## 📖 Project Overview

**Tales of Wisdom** is an interactive 3D gamified educational platform that integrates core Computer Science pedagogy into an engaging narrative.

This repository hosts the official **Verified Engineering Architecture Dashboard**, an interactive web application engineered with a modern frosted liquid-glass aesthetic to reflect the actual verified state of the codebase, 3D WebGL pipeline, and PostgreSQL database.

* **Live Interactive Dashboard**: [https://leena-77.github.io/Tales-Of-Wisdom/](https://leena-77.github.io/Tales-Of-Wisdom/)

---

## 🏛️ 5-Layer Architectural Blueprint & Progress (FYP-1 Audited Scope)

For the FYP-1 evaluation scope:
* **Playable 3D Walk-around Chamber, AI Narrative RAG, and Game Logic Engine are deferred to FYP-2 (0% completed)**.
* The **42.0% Audited Progress** is strictly grounded in the completed **Frontend UI/UX, 3D Galaxy, 3D Parchment Book & 3D Character Avatars (16.0%)**, **Scholar Authentication & Backend Architecture (16.0%)**, and **Curriculum Specs (10.0%)**.

```
[👤 Player] ➔ [🎨 1. Frontend & 3D (25%)] ➔ [⚙️ 2. Backend & DB (25%)] ➔ [🎮 3. Game Logic (15%)] ➔ [🤖 4. AI Narrative RAG (20%)] ➔ [📚 5. Curriculum (15%)]
```

### Mathematical Weight & Audit Breakdown (Total = 42.0%)

$$\text{Overall FYP-1 Progress} = 10.0\% + 0.0\% + 0.0\% + 16.0\% + 16.0\% = \mathbf{42.0\%}$$

| # | Architecture Layer | Layer Weight | Audited Tasks | Layer Done % | Earned FYP Contribution | Current Status |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: |
| **1** | **Curriculum & Pedagogy Specs** | **15.0%** | **3 of 4 Done** | **66.7%** | **+10.0%** | `In Progress (Active)` |
| **2** | **AI Narrative RAG Layer** | **20.0%** | **0 of 5 Done** | **0.0%** | **+0.0%** | `Deferred for FYP-2` |
| **3** | **Game Logic Engine** | **15.0%** | **0 of 5 Done** | **0.0%** | **+0.0%** | `Deferred for FYP-2` |
| **4** | **Scholar Authentication & Backend Tier** | **25.0%** | **4 of 6 Done** | **64.0%** | **+16.0%** | `In Progress (Active)` |
| **5** | **Frontend UI/UX & 3D WebGL Layer** | **25.0%** | **5 of 7 Done** | **64.0%** | **+16.0%** | `In Progress (Active)` |
| **TOTAL** | **Entire Verified FYP System** | **100.0%** | **12 of 27 Done** | **42.0%** | **42.0% of System** | **84.0% of 50% Final-Term Target** |

---

## ⚡ Verified Deliverables Checklist

### 1. Curriculum & Pedagogy Specs (Weight: 15.0% | Done: 66.7% → +10.0%)
- [x] **Extract & split real textbook chapters into structured Markdown** (Parts 1 to 4, 11,000+ lines) `[+3.5%]`
- [x] **Interactive 3-Step Learning Loop: Concept -> Practice -> Assessment** (Learn -> Apply -> Test) `[+3.5%]`
- [x] **Initial 5-question student skill assessment & onboarding quiz** `[+3.0%]`
- [ ] *Author interactive storyline scripts & guided hint decision trees for remaining CS domains* `[+5.0%]`

### 2. AI Narrative RAG Layer (Weight: 20.0% | Deferred for FYP-2 → +0.0%)
- [ ] *PostgreSQL pgvector schema table (`book.js`) with 768-dimension vector support (Deferred FYP-2)* `[+4.0%]`
- [ ] *Python embedding pipeline using Ollama `nomic-embed-text` (Deferred FYP-2)* `[+4.0%]`
- [ ] *Next.js Server Action (`socratic_rag.js`) with cosine similarity search & Gemini prompt injection (Deferred FYP-2)* `[+4.0%]`
- [ ] *End-to-end WebSocket / streaming integration from Socratic engine directly into 3D Room HUD (Deferred FYP-2)* `[+4.0%]`
- [ ] *Real-time hallucination guardrail & citation verification pipeline (Deferred FYP-2)* `[+4.0%]`

### 3. Game Logic Engine (Weight: 15.0% | Deferred for FYP-2 → +0.0%)
- [ ] *Mathematical formulation of Struggle Score ($S$) & Shadow Meter threshold ($M$) (Deferred FYP-2)* `[+3.0%]`
- [ ] *Dynamic XP & Insight Points mathematical reward formulas (Deferred FYP-2)* `[+3.0%]`
- [ ] *Player profiling engine (`persona.js`) mapping learner styles & adaptive pace (Deferred FYP-2)* `[+3.0%]`
- [ ] *Wire real-time 3D room player events to trigger `challenge_attempts` mutations (Deferred FYP-2)* `[+3.0%]`
- [ ] *Dynamic visual feedback & room lighting linked to player progress (Deferred FYP-2)* `[+3.0%]`

### 4. Scholar Authentication & Backend Architecture (Weight: 25.0% | Done: 64.0% → +16.0%)
- [x] **Neon PostgreSQL setup with Drizzle ORM** (17 relational schema tables & 7 migrations) `[+4.0%]`
- [x] **Complete Scholar Authentication** (Signup, bcrypt hashing, Login session management) `[+4.0%]`
- [x] **Automated OTP verification with Nodemailer & secure token expiration** `[+4.0%]`
- [x] **Complete Password Reset flow** (`ResetPasswordScreen.jsx` & Server Action) `[+4.0%]`
- [ ] *Active 3D gameplay session state persistence & reconnection logic (Deferred FYP-2)* `[+4.5%]`
- [ ] *HNSW vector index deployment on `book` table for 10x query acceleration (Deferred FYP-2)* `[+4.5%]`

### 5. Frontend UI/UX & 3D WebGL Layer (Weight: 25.0% | Done: 64.0% → +16.0%)
- [x] **Next.js 14 client shell, screen routing, and golden cosmic UI system** `[+3.2%]`
- [x] **Interactive 3D Overworld Particle Galaxy with dynamic camera choreography** `[+3.2%]`
- [x] **3D Living Parchment Book** (GLB models, orbit controls, domain tab switching) `[+3.2%]`
- [x] **3D Character Pipeline: Base 3D character modeling & texturing for Male & Female player avatars** `[+3.2%]`
- [x] **Character Rigging & Mixamo WebGL Runtime Animation integration for Player Avatars** `[+3.2%]`
- [ ] *Playable 3D Walk-around Colonnade Chamber using Three.js / R3F (Deferred FYP-2)* `[+4.5%]`
- [ ] *Mounting avatars, room collisions & remaining 3 character models (Deferred FYP-2)* `[+4.5%]`

---

## 🛠️ Technology Stack
* **Frontend Framework**: Next.js 14 (App Router), React, Tailwind CSS
* **3D Graphics & Animation**: Three.js, React Three Fiber (R3F), GLTF/GLB models, Mixamo retargeting
* **Database & Persistence**: Neon Serverless PostgreSQL with Drizzle ORM
* **Vector Embeddings (FYP-2 Target)**: `pgvector` with 768-dimension embeddings via Ollama (`nomic-embed-text`)
* **AI Orchestration (FYP-2 Target)**: Google Gemini API with Socratic prompt injection
