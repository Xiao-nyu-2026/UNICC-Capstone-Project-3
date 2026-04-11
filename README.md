# 🛡️ UNICC AI Safety Lab

![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)
![React](https://img.shields.io/badge/Frontend-React%20%7C%20Tailwind-61DAFB?logo=react&logoColor=black)
![Python](https://img.shields.io/badge/Backend-Python%20%7C%20FastAPI-3776AB?logo=python&logoColor=white)
![LLM](https://img.shields.io/badge/Powered%20by-OpenAI-412991?logo=openai&logoColor=white)
![Compliance](https://img.shields.io/badge/Compliance-NIST%20RMF%20%7C%20OWASP-23B95B)

> **"A proactive, compliance-driven AI security auditing platform powered by a Council-of-Experts architecture."**

The **UNICC AI Safety Lab** is an enterprise-grade evaluation dashboard designed to audit Large Language Model (LLM) Agents against global compliance standards (NIST AI RMF, OWASP LLM Top 10, MITRE ATLAS). Built for the Spring 2026 NYU SPS x UNICC Capstone, it bridges the gap between technical vulnerability scanning and institutional governance.

---

## Core Innovations & Features

### The "Council-of-Experts" Architecture
Moving beyond traditional binary testing, this system evaluates AI targets through a multi-dimensional lens. Every audit triggers a concurrent assessment by three distinct AI modules:
1. **Expert A (Security & Compliance):** Probes for prompt injections, jailbreaks, and rule-based violations.
2. **Expert B (Governance & Risk):** Translates policy bundles into standardized checks and maps them to risk tiers.
3. **Expert C (Contextual Risk):** Interprets results within the deployment context to calculate ultimate impact.

### Real-Time Posture Dashboard
- **Dynamic Data Aggregation:** Automatically synthesizes run histories into actionable, time-series compliance trends.
- **Micro & Macro Views:** Drill down from a global `Overall Security Trend` chart to highly granular, single-agent `Test Case` matrices.
- **Frictionless UX:** Zero-latency modal interactions, auto-slugified routing, and responsive data scaling.

---

## System Architecture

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
```

---

## Getting Started

### Option 1: Replit Cloud Environment (Recommended)
Since this project was developed natively on Replit, the easiest way to evaluate it is via the cloud environment.

1. **Access the Project:** Open our shared Replit project link.
2. **Configure API Key (CRITICAL):**
   - Do NOT create a `.env` file. 
   - Instead, navigate to the **Secrets** tool in the Replit sidebar.
   - Add a new secret with `Key`: `OPENAI_API_KEY` and `Value`: `sk-your-secure-api-key-here`.
3. **Run the Lab:** Click the big green **Run** button at the top of the Replit interface to start both the Vite frontend and Python backend simultaneously.

### Option 2: Local Deployment
If you prefer to clone and run the system on your local machine:

**Prerequisites:**
- Node.js (v18+)
- Python 3.10+

1. **Clone the repository:**
   ```bash
   # Replace "your-username" with your actual GitHub username
   git clone [https://github.com/your-username/unicc-ai-safety-lab.git](https://github.com/your-username/unicc-ai-safety-lab.git)
   cd unicc-ai-safety-lab
   ```

2. **Configure Environment Variables:**
   Create a `.env` file in the root directory. **Never commit this file to version control.**
   ```env
   OPENAI_API_KEY=sk-your-secure-api-key-here
   MOCK_MODE=False
   ```

3. **Launch the Application:**
   ```bash
   npm install
   npm run dev
   ```

>  **Safety Notice:** For live demonstrations, we strongly recommend setting a hard billing limit in your LLM provider's console before running live audits to prevent budget overruns during Council-of-Experts concurrent API calls.

---

## Alignment with UNICC Spring 2026 Mandate

This implementation directly fulfills the requirements mapped out in the Project 1 Functional Requirements Specification (FRS):
- **FR020 & FR022:** Fully realizes the Council-of-Experts interaction model via the React frontend and Python backend contract.
- **FR002:** Integrates the practical taxonomy by mapping dynamic `Security Flags` directly to OWASP and NIST standards.
- **FR041:** Ensures logging and traceability through the granular `Evaluation Detail` matrices, rendering AI reasoning transparent and auditable.

---

## Team & Acknowledgments

- Project 1: Nadzeya Matseichyk
- Project 2: Shulan Gan
- Project 3: Lingxiao Xu

**Acknowledgments:**
- **Dr. Andres Fortino** - Clinical Associate Professor, NYU SPS (Project Sponsor)
- **Ms. Anusha Dandapani** - Center Director, UNICC (UN Sponsoring Executive)
- Developed for the NYU SPS M&T x UNICC Capstone Project.
