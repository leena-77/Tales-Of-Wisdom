# Tales of Wisdom — FYP Engineering Architecture Dashboard

> **Final Year Project (FYP) 2026–2027**  
> **Project Name:** Tales of Wisdom  
> **Student Developers:** Aleena Memon (2380107) & Rauf Shahid (2380131)  
> **Project Supervisor:** Laviza Asif  
> **Current Audited Progress:** **42.0% Baseline** (17 of 29 Deliverables Verified)  
> **Mid-Term Viva Milestone Target:** 1 December 2026  

---

## 📖 Project Overview

**Tales of Wisdom** is a 3D gamified educational platform that integrates core Computer Science pedagogy into an interactive narrative.

This repository hosts the official **Verified Engineering Architecture Dashboard**, a single-page interactive web application engineered to reflect the actual verified state of the codebase, 3D WebGL pipeline, and PostgreSQL database.

---

## 🏛️ 5-Layer Architectural Blueprint & Progress

The entire platform is divided into **5 Core Technical Layers** directly corresponding to our system architecture:

```
[👤 Player] ➔ [🎨 1. Frontend & 3D (25%)] ➔ [⚙️ 2. Backend & DB (25%)] ➔ [🎮 3. Game Logic (15%)] ➔ [🤖 4. AI Narrative RAG (20%)] ➔ [📚 5. Curriculum (15%)]
```

### Mathematical Weight & Audit Breakdown (Total = 42.0%)

$$\text{Overall Project Progress} = 7.5\% + 9.0\% + 6.0\% + 13.5\% + 6.0\% = \mathbf{42.0\%}$$

| # | Architecture Layer | Layer Weight | Audited Tasks | Layer Done % | Earned FYP Contribution | Current Status |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: |
| **1** | **Curriculum & Pedagogy Layer** | **15.0%** | **3 of 5 Done** | **50.0%** | **+7.5%** | `In Progress` |
| **2** | **AI Narrative RAG Layer** | **20.0%** | **3 of 5 Done** | **45.0%** | **+9.0%** | `In Progress` |
| **3** | **Game Logic Engine** | **15.0%** | **3 of 5 Done** | **40.0%** | **+6.0%** | `In Progress` |
| **4** | **Backend & Database Architecture** | **25.0%** | **4 of 6 Done** | **54.0%** | **+13.5%** | `In Progress` |
| **5** | **Frontend & 3D WebGL Layer** | **25.0%** | **4 of 8 Done** | **24.0%** | **+6.0%** | `In Progress` |
| **TOTAL** | **Entire Verified FYP System** | **100.0%** | **17 of 29 Done** | **42.0%** | **42.0% of System** | **84% of Mid-Term Target** |

---

## ⚡ Verified Deliverables Checklist

### 1. Curriculum & Pedagogy Layer (Weight: 15% | Done: 50% → +7.5%)
- [x] **Extract & split real textbook chapters into structured Markdown** (Parts 1 to 4, 11,000+ lines) `[+2.5%]`
- [x] **Map Bloom's Taxonomy & Beat Trio learning pedagogy** (Learn -> Apply -> Test) `[+2.5%]`
- [x] **Formulate 5-question Diagnostic Onboarding battery** (Huang 2023 / Chi Effect) `[+2.5%]`
- [ ] *Author complete narrative scripts for remaining 4 CS domains* (Networks, OOP, OS, Architecture) `[+4.0%]`
- [ ] *Formalize Socratic dialogue decision trees for dynamic hints* `[+3.5%]`

### 2. AI Narrative RAG Layer (Weight: 20% | Done: 45% → +9.0%)
- [x] **PostgreSQL pgvector schema table** (`book.js`) with 768-dimension vector support `[+3.0%]`
- [x] **Python embedding pipeline using Ollama** `nomic-embed-text` `[+3.0%]`
- [x] **Next.js Server Action** (`socratic_rag.js`) with cosine similarity search & Gemini 3.8 prompt injection `[+3.0%]`
- [ ] *End-to-end WebSocket / streaming integration from Socratic engine directly into 3D Room HUD* `[+6.0%]`
- [ ] *Real-time hallucination guardrail & citation verification pipeline* `[+5.0%]`

### 3. Game Logic Engine (Weight: 15% | Done: 40% → +6.0%)
- [x] **Mathematical formulation of Struggle Score ($S$) & Shadow Meter threshold ($M$)** `[+2.0%]`
- [x] **Dynamic XP & Insight Points mathematical reward formulas** `[+2.0%]`
- [x] **Diagnostic Persona Engine** (`persona.js`) calculating 5 archetypes & Anxiety Clamp `[+2.0%]`
- [ ] *Wire real-time 3D room player events to trigger challenge_attempts mutations* `[+5.0%]`
- [ ] *Dynamic visual opacity mapping (Zeigarnik Effect) linked to live Struggle Score* `[+4.0%]`

### 4. Backend & Database Architecture (Weight: 25% | Done: 54% → +13.5%)
- [x] **Neon PostgreSQL setup with Drizzle ORM** (17 relational schema tables & 7 migrations) `[+4.0%]`
- [x] **Complete Scholar Authentication** (Signup, bcrypt hashing, Login session management) `[+3.5%]`
- [x] **Automated OTP verification with Nodemailer & secure token expiration** `[+3.0%]`
- [x] **Complete Password Reset flow** (`ResetPasswordScreen.jsx` & Server Action) `[+3.0%]`
- [ ] *Active 3D gameplay session state persistence & reconnection logic* `[+6.5%]`
- [ ] *HNSW vector index deployment on `book` table for 10x query acceleration* `[+5.0%]`

### 5. Frontend & 3D WebGL Layer (Weight: 25% | Done: 24% → +6.0%)
- [x] **Next.js 14 client shell, screen routing, and golden cosmic UI system** `[+1.5%]`
- [x] **Interactive 3D Overworld Particle Galaxy with dynamic camera choreography** `[+1.5%]`
- [x] **3D Living Parchment Book** (GLB models, orbit controls, domain tab switching) `[+1.5%]`
- [x] **3D Character Pipeline: Base 3D character modeling & texturing for Male & Female player avatars** (2 of 5 modeled) `[+1.5%]`
- [ ] *Character Rigging & WebGL Runtime Animation integration for Player Avatars* `[+4.0%]`
- [ ] *Remaining 3 character models (AI Narrator, Shadow Male, Shadow Female)* `[+4.5%]`
- [ ] *First playable 3D Walk-around Colonnade Chamber using Three.js / R3F* `[+5.5%]`
- [ ] *Mount and retarget VRM/GLTF avatar models inside the 3D room* `[+5.0%]`

---

## 🌐 Live GitHub Pages Deployment

The live interactive dashboard is hosted at:
🔗 **[https://leena-77.github.io/Tales-Of-Wisdom/](https://leena-77.github.io/Tales-Of-Wisdom/)**

### Local Run:
1. Clone the repo:
   ```bash
   git clone https://github.com/leena-77/Tales-Of-Wisdom.git
   cd Tales-Of-Wisdom
   ```
2. Open `index.html` directly in any web browser. Zero external dependencies required.

---

## 👥 Academic Information

| Attribute | Details |
| :--- | :--- |
| **Project** | **Tales of Wisdom** |
| **Scope** | Final Year Project (FYP) 2026–2027 |
| **Student** | **Aleena Memon (2380107)** — Frontend, 3D WebGL Pipeline & UI Architecture |
| **Student** | **Rauf Shahid (2380131)** — Backend Services, Database & AI RAG Integration |
| **Supervisor** | **Laviza Asif** — Academic Guidance & Project Supervision |
