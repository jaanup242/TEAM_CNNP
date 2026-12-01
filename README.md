<div align="center">

# 🔥 HackForge

### AI-Powered Project Engineering & Audit System

**Build it. Verify it. Prove it.**

Submitted to **AI Builders Hackathon** 🚀

[![License](https://img.shields.io/badge/license-MIT-blue)]()
[![Status](https://img.shields.io/badge/status-hackathon--submission-orange)]()
[![Built with](https://img.shields.io/badge/built%20with-Claude%20API-purple)]()

[Demo](#-demo) · [Problem](#-the-problem) · [How It Works](#-how-it-works) · [Getting Started](#-getting-started) · [Team](#-team)

</div>

---

## 📌 Overview

HackForge turns a hackathon problem statement into structured, traceable requirements — then verifies whether those requirements are **actually implemented** in a codebase, using repository evidence, deterministic checks, and AI-assisted reasoning.

It answers one question every hackathon team dreads at judging time:

> **"Did we actually build what we said we built — and can we prove it?"**

---

## 🎥 Demo

> _Add your demo video / GIF / live link here_

- 🔗 Live demo: `[link]`
- 🎬 Demo video: `[link]`
- 🖼️ Screenshots: `[link or embed images]`

---

## ❗ The Problem

Hackathon teams build under extreme time pressure. That leads to common, hard-to-spot failure modes:

- Requirements that are partially implemented
- Code that exists but isn't actually wired up
- Missing tests
- Docs that fall behind the real implementation
- Claimed features with no concrete evidence
- Teams losing track of what's actually done vs. still in progress

Judges end up trusting a demo and a pitch — not evidence.

## 💡 The Solution

HackForge runs a **verification pipeline** that connects your problem statement directly to your code:

```text
Problem Statement
        ↓
Requirements Extraction        ← AI parses the problem into atomic, testable requirements
        ↓
Repository Scan                ← static analysis of the actual codebase
        ↓
Evidence Collection             ← code, tests, commits, and docs linked to each requirement
        ↓
AI Reasoning                    ← cross-checks evidence against requirement intent
        ↓
Verdict                         ← ✅ Implemented / ⚠️ Partial / ❌ Missing / 🕵️ Unverifiable
        ↓
Recommended Action              ← concrete next step to close the gap
```

The result is a traceable, defensible report you can hand to judges — not just a demo.

---

## ⚙️ How It Works

1. **Paste in your problem statement** (or the hackathon prompt itself)
2. HackForge extracts numbered, testable requirements
3. Point it at your repo — it scans code, tests, commits, and docs
4. Its reasoning engine matches evidence to intent, not just keywords
5. You get a verdict per requirement, plus what to fix before submission

---

## ✨ Features

- 📋 **Requirement Extraction** — unstructured prompt → structured requirement IDs with acceptance criteria
- 🔍 **Repository Audit** — structure, dependency graph, dead code, test coverage
- 🧾 **Evidence Engine** — links every requirement to real code/tests/commits/docs
- 🤖 **AI Reasoning Layer** — judges partial or ambiguous implementation, not just string matches
- 📊 **Verdict Dashboard** — visual pass/fail/partial breakdown of the whole project
- 🛠️ **Actionable Output** — every gap ships with a concrete next step

---

## 🏗️ Architecture

```text
┌──────────────────────┐    ┌───────────────────────┐    ┌─────────────────────┐
│  Problem Statement    │ ─▶ │  Requirements Engine   │ ─▶ │  Traceability Store  │
└──────────────────────┘    └───────────────────────┘    └─────────────────────┘
                                                                      │
                                                                      ▼
┌──────────────────────┐    ┌───────────────────────┐    ┌─────────────────────┐
│  Verdict + Report      │ ◀─ │   Reasoning Engine     │ ◀─ │  Evidence Collector  │
└──────────────────────┘    └───────────────────────┘    └─────────────────────┘
```

## 🧰 Tech Stack

> _Update with your actual stack_

| Layer | Tech |
|---|---|
| Frontend | React / Next.js + Tailwind CSS |
| Backend | Node.js / Python (FastAPI) |
| AI | Claude API |
| Repo Analysis | AST parsing, git log inspection |
| Storage | SQLite / Postgres |
| Deployment | Docker, Vercel / Render |

---

## 🚀 Getting Started

### Prerequisites
```bash
node >= 18
git
```

### Install
```bash
git clone https://github.com/<your-org>/hackforge.git
cd hackforge
npm install
cp .env.example .env   # add your API keys
```

### Run locally
```bash
npm run dev
```

### Run an audit
```bash
hackforge audit \
  --problem-statement ./problem.md \
  --repo ./target-project \
  --output ./report.json
```

---

## 📊 Sample Output

```json
{
  "requirement_id": "REQ-004",
  "description": "User authentication must support OAuth login",
  "status": "⚠️ Partial",
  "evidence": [
    { "type": "code", "ref": "src/auth/oauth.ts" },
    { "type": "test", "ref": "none found" }
  ],
  "reasoning": "OAuth handler exists and is wired to the login route, but no automated test verifies the flow.",
  "recommended_action": "Add integration test for OAuth callback."
}
```

---

## 🗂️ Project Structure

```text
hackforge/
├── requirements-engine/     # problem statement → structured requirements
├── repo-scanner/            # static analysis + dependency graph
├── evidence-collector/      # links code/tests/docs to requirement IDs
├── reasoning-engine/        # AI cross-checking logic
├── dashboard/               # verdict visualization UI
└── cli/                     # hackforge command-line tool
```

---

## 🏆 Why This Matters for Judging

Judges don't just want a demo — they want proof of engineering rigor. HackForge gives teams (and judges):

- A live, defensible answer to *"what did you actually build?"*
- A way to surface gaps before judging, not during Q&A
- A structured report that doubles as submission documentation

---

## 🧭 What's Next

- [ ] Multi-language repo support (JS/TS, Python, Go, Rust)
- [ ] GitHub Action for CI-integrated verification
- [ ] Confidence scoring per verdict
- [ ] Export to PDF for hackathon submission packets

---

## 👥 Team

> _Add team member names, roles, and links (GitHub/LinkedIn)_

| Name | Role | Links |
|---|---|---|
| — | — | — |

---

## 📄 License

MIT — see [LICENSE](LICENSE).

---

<div align="center">
Built for <b>AI Builders Hackathon</b> 🔥
</div>
