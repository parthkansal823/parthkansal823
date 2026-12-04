# Hi, I'm Parth Kansal 👋

**Software Engineer** · AI · Security · Full-Stack · Mohali, India  
🎓 B.E. CSE (Hons.), Information Security (IBM) · Chandigarh University · 2023–2027 · CGPA 8.24

I build systems end to end — the data, the model, the backend, the dashboard and the tests that prove it works. Lately that means **ML and security inside real systems**: a learned query optimizer that made PostgreSQL 3.8× faster on held-out benchmark queries, a deception layer that catches web attackers by the bait they take, and a crisis-response network that triages alerts in 11 languages.

I care about measured results: baselines, ablations, confidence intervals, CI on every push, and writing down what *didn't* work.

[![Portfolio](https://img.shields.io/badge/Portfolio-parthkansal823.github.io-111111?logo=githubpages&logoColor=white)](https://parthkansal823.github.io/)
[![Resume](https://img.shields.io/badge/Resume-View-4285F4?logo=readdotcv&logoColor=white)](https://parthkansal823.github.io/resume/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-kpartha238-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/kpartha238/)
[![Email](https://img.shields.io/badge/Email-parth.kansal823%40gmail.com-D14836?logo=gmail&logoColor=white)](mailto:parth.kansal823@gmail.com)
[![LeetCode](https://img.shields.io/badge/LeetCode-460%2B%20solved-FFA116?logo=leetcode&logoColor=white)](https://leetcode.com/u/user-23Apk/)

📬 Open to **SDE, AI and data roles & internships** · graduating 2027

---

## 📄 Research

| Paper | Status | Code |
|---|---|---|
| **Pricing Deception: Deciding When a Web Attack Detector Should Probe** · [paper](https://drive.google.com/file/d/1JI3W2vpohE4XugxnRefmaIX2gtqSEv4N/view) | ITI 2026 | [Active-Deception-Framework](https://github.com/parthkansal823/Active-Deception-Framework) |
| **When the Instrument Is the Defect: Silent Measurement Failures in a Learned Query Optimizer** | IEEE manuscript | [DB_QueryOptimizer](https://github.com/parthkansal823/DB_QueryOptimizer) |
| **Models Advise, Humans Decide: Evaluating Adaptive Access Control for Zero Trust** | IEEE manuscript | [AccessJury](https://github.com/parthkansal823/AccessJury) |
| **LLM Red-Team Agents vs. Real Bots: Do Synthetic Honeypot Sessions Transfer?** · with Keshav | IEEE manuscript | [honeypot-sim2real](https://github.com/parthkansal823/honeypot-sim2real) |

---

## 🚀 Featured Work

### 🧠 [Learned Query Optimizer](https://github.com/parthkansal823/DB_QueryOptimizer) · [write-up](https://parthkansal823.github.io/work/learned-query-optimizer/)
An ML layer on top of PostgreSQL that tries alternative join plans, times each one for real and learns which plan wins for each query — and steps back to PostgreSQL's own plan when it isn't confident.
- On 8 held-out Join Order Benchmark queries (IMDB, 74M rows), total runtime fell from **21.7 s to 5.7 s — 3.8× faster**; JOB 17c alone went from 21.6 s to 2.0 s
- A conformal safety gate and a regression guard, so an unsure model never makes a query slower
- **1,414 tests** in CI, 18 of them against a live PostgreSQL 18 with `pg_hint_plan`

`Python` `FastAPI` `PostgreSQL 18` `LightGBM` `scikit-learn` `React` `Docker`

### 🛡️ [Active Deception Framework](https://github.com/parthkansal823/Active-Deception-Framework) · [try the demo](https://parthkansal823.github.io/probe/) · [write-up](https://parthkansal823.github.io/work/active-deception-framework/)
My final-year project and the code behind the ITI 2026 paper. A reverse proxy that, when unsure about a visitor, slips invisible bait into responses — a fake database error, an unused JSON field — and moves anyone who acts on it into a consistent decoy copy of the site.
- Recall rose from **0.889 to 0.943** over the passive baseline across 99 paired seeds (McNemar p = 1.9×10⁻⁹⁵)
- **0 of 7,920** benign sessions diverted; decoys held **0.00%** contradictions over 286 consistency probes
- Covers SQL injection, IDOR and OTP bypass

`Python` `FastAPI` `Reverse proxy` `Deception` `Docker`

### 🔐 [AccessJury](https://github.com/parthkansal823/AccessJury) · [write-up](https://parthkansal823.github.io/work/accessjury/)
Zero-trust adaptive IAM where the model only advises: every request gets a calibrated risk score, anything uncertain goes to a jury of human reviewers, and every grant is timed, logged and revocable. A joint major project.
- Risk model on real LANL enterprise authentication data — **14.3M events** processed, 3.9M held out — with conformal prediction sets
- Passkeys, TOTP and recovery codes; a SHA-256 hash-chained audit trail with Merkle proofs; grants anchored on a Solidity registry
- **495 automated checks** across the backend, SDKs, contracts, a live chain and the browser

`Python` `FastAPI` `React 19` `TypeScript` `Solidity` `Docker`

### 🍯 [LLM Red-Team vs Real Attackers](https://github.com/parthkansal823/honeypot-sim2real) · [write-up](https://parthkansal823.github.io/work/honeypot-sim2real/)
Can you train an attack detector on traffic from AI attacker agents instead of real intruders? LLM attackers worked a Cowrie SSH honeypot one command at a time, and their sessions were measured against **76,785 real ones**. So far, the answer is no.
- Trained on real sessions, a classifier scored 0.983 macro-F1 on real traffic; trained on synthetic sessions, **0.205**
- The agents went for credentials in 97.5% of sessions; real bots did in 1.2%
- Every label checked by two blind annotators (Cohen's κ = 0.898)

`Python` `Cowrie` `Paramiko` `LLM agents` `scikit-learn`

---

## 🌐 Products

### 🏪 [IntelliInventory](https://github.com/parthkansal823/IntelliInventory) · [write-up](https://parthkansal823.github.io/work/intelliinventory/)
Inventory, GST billing and udhaar khata for a kirana store, with an AI copilot you can ask *“aaj ki sale kitni hui?”* in Hinglish. It runs free and local, and anything that changes stock waits for a person to approve it.
- A GST bill in 3 steps, UPI QR collection, WhatsApp udhaar reminders, in English or हिंदी
- The copilot delegates to 4 specialist agents over **28 typed tools**; the same registry backs an MCP server
- Festival-aware Holt-Winters forecasts draft reorders, and a 300-run Monte-Carlo simulator stress-tests the policy

`Python` `FastAPI` `React 19` `TypeScript` `MCP` `Ollama` `PostgreSQL`

### 💻 [CodeChatter](https://github.com/parthkansal823/CodeChatter) · [write-up](https://parthkansal823.github.io/work/code-chatter/)
A collaborative IDE in the browser: everyone in a room edits the same files live and runs them in the room's own locked-down sandbox.
- Code runs in **31 languages**, each room in its own container or Kubernetes pod with no internet access
- **5 one-click databases** per room — PostgreSQL, MySQL, MariaDB, MongoDB and Redis
- Edits merge through a Yjs CRDT with live cursors and follow mode

`TypeScript` `Next.js` `NestJS` `Yjs` `PostgreSQL` `Docker` `Kubernetes`

### 🆘 [NeighbourAid](https://github.com/parthkansal823/NeighbourAid) · [live demo](https://neighbouraid-demo.kansalp-parth.workers.dev/) · [write-up](https://parthkansal823.github.io/work/neighbouraid/)
Hyperlocal crisis response: alerts reach volunteers within 5 km in real time, with volunteer matching and live tracking on a map.
- Triage in **11 languages** scores **95%** on its labelled test set and catches **17/17** critical reports, at 0.06 ms a report with no model to run
- Guided voice reporting and an offline queue; the web app and an Android build share 13 routes

`React` `FastAPI` `MongoDB` `WebSockets` `llama.cpp` `Capacitor`

---

## 🧩 More Projects

| Project | What it is | Stack |
|---|---|---|
| **[Shopper](https://github.com/parthkansal823/shopper)** · [live](https://shopper-ap823.netlify.app/) | Calendly-style booking with OTP-confirmed slots, reminders and reschedules; a month view cut from ~154 database queries to 5 | `React` `FastAPI` `MongoDB Atlas` `Google Calendar API` |
| **[System Log Analyzer](https://github.com/parthkansal823/System-Log-Analyzer-Anomaly-Detector)** | Real-time log anomaly detector: 3 pluggable strategies, O(n) sliding-window detection | `C++17` `STL` `CMake` |
| **[FocusFlow](https://github.com/parthkansal823/FocusFlow)** · [Edge add-on](https://microsoftedge.microsoft.com/addons/detail/glacmadplmgfnkgideemeebnhjgddgbo) | Study-mode browser extension: blocks Shorts and Reels, and checks unknown pages with a local AI model | `JavaScript` `Manifest V3` `Ollama` |
| **[Diabetes Prediction](https://github.com/parthkansal823/Diabetes-Prediction-using-Soft-Computing)** | IIT Ropar summer school: a tuned Random Forest at 77% accuracy and 72% recall on the Pima dataset | `Python` `scikit-learn` `pandas` |

---

## ⚙️ Tech Stack

| Domain | Stack |
|---|---|
| **Languages** | Python · C/C++ · Java · JavaScript · TypeScript · SQL |
| **AI / ML** | PyTorch · TensorFlow · scikit-learn · LightGBM · NLP · LLMs · RAG · AI agents · MCP |
| **Backend** | FastAPI · NestJS · REST · WebSockets |
| **Frontend** | React · Next.js · Tailwind CSS |
| **Data** | PostgreSQL · MongoDB · MySQL · Redis |
| **Cloud & DevOps** | Microsoft Azure · Docker · Kubernetes · GitHub Actions · Linux |
| **Testing** | Pytest · Postman · CI on every push |

---

## 🏅 Experience & Credentials

- **IIT Ropar** — Summer School Intern, May–July 2024: diabetes prediction with soft computing on real medical data
- **Certifications** — ISC2 Certified in Cybersecurity (CC) · Microsoft Azure Fundamentals (AZ-900) · Cisco Networking Essentials · IBM RDBMS
- **Achievements** — Top 10 finalist, E-Suraksha Hackathon · 460+ LeetCode problems · HackerRank 6★ C++, 5★ Problem Solving · IIT Madras BS Foundation Level (Data Science)

---

## 🔬 Current Focus

- **ML for systems** — learned query optimization, uncertainty, and knowing when a model should *not* act
- **AI security** — active deception, attack detection, and testing defences against LLM-driven attackers
- **Zero-trust identity** — risk models that advise, and people who decide
- **Engineering fundamentals** — DSA, system design, testing, and shipping end to end

---

I'm looking for teams building AI-native products and dependable systems. Say hi at [parth.kansal823@gmail.com](mailto:parth.kansal823@gmail.com).
