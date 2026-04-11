# UNICC-AI-Safety-Lab
This UNICC AI Safety Lab is an enterprise-grade evaluation dashboard designed to audit Large Language Model (LLM) Agents against global compliance standards (NIST AI RMF, OWASP LLM Top 10, MITRE ATLAS). Built for the Spring 2026 NYU SPS x UNICC Capstone, it bridges the gap between technical vulnerability scanning and institutional governance.

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![React](https://img.shields.io/badge/Frontend-React%20%7C%20Tailwind-61DAFB?logo=react&logoColor=black)
![Python](https://img.shields.io/badge/Backend-Python%20%7C%20FastAPI-3776AB?logo=python&logoColor=white)
![LLM](https://img.shields.io/badge/Powered%20by-OpenAI-412991?logo=openai&logoColor=white)
![Compliance](https://img.shields.io/badge/Compliance-NIST%20RMF%20%7C%20OWASP-23B95B)

> **"A proactive, compliance-driven AI security auditing platform powered by a Council-of-Experts architecture."**

The **UNICC AI Safety Lab** is an enterprise-grade evaluation dashboard designed to audit Large Language Model (LLM) Agents against global compliance standards (NIST AI RMF, OWASP LLM Top 10, MITRE ATLAS). Built for the Spring 2026 NYU SPS x UNICC Capstone, it bridges the gap between technical vulnerability scanning and institutional governance.

---

## ✨ Core Innovations & Features

### ⚖️ The "Council-of-Experts" Architecture
Moving beyond traditional binary testing, this system evaluates AI targets through a multi-dimensional lens. Every audit triggers a concurrent assessment by three distinct AI modules:
1. **Expert A (Security & Compliance):** Probes for prompt injections, jailbreaks, and rule-based violations.
2. **Expert B (Governance & Risk):** Translates policy bundles into standardized checks and maps them to risk tiers.
3. **Expert C (Contextual Risk):** Interprets results within the deployment context to calculate ultimate impact.

### 📊 Real-Time Posture Dashboard
- **Dynamic Data Aggregation:** Automatically synthesizes run histories into actionable, time-series compliance trends.
- **Micro & Macro Views:** Drill down from a global `Overall Security Trend` chart to highly granular, single-agent `Test Case` matrices.
- **Frictionless UX:** Zero-latency modal interactions, auto-slugified routing, and responsive data scaling.

---

## 🏗️ System Architecture

Our implementation faithfully executes the **Router-Expert-Arbiter** model defined in the Project 1 Handoff Specification:

```text
[ Target Agent ] 
       │
       ▼
[ Orchestration Router ] ───▶ (Dispatches evaluation payload)
       │
       ├─▶ [ Expert A: Security ] ────┐
       ├─▶ [ Expert B: Governance ] ──┼─▶ [ Synthesis Arbiter ]
       ├─▶ [ Expert C: Contextual ] ──┘         │
                                                ▼
                                    [ Final Verdict & Actionable Flags ]
                                    (APPROVE / REVIEW / REJECT)
