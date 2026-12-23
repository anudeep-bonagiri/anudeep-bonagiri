<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=200&section=header&text=Anudeep%20Bonagiri&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Agentic%20AI%20Systems,%20Measured%20Honestly&descAlignY=58&descSize=18" width="100%" alt="header" />

<a href="https://github.com/anudeep-bonagiri">
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1000&color=36BCF7&center=true&vCenter=true&width=620&lines=Agentic+AI,+retrieval,+and+the+evals+that+keep+it+honest;Founder+%40+Cruze+%C2%B7+CS+%26+Neuroscience+%40+UTSA;I+ship+with+an+eval+harness,+not+just+a+demo;If+it+isn't+O(1)+latency,+it's+a+slow+pit+stop" alt="typing" />
</a>

<br/>

<a href="https://linkedin.com/in/anudeep-bonagiri"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="mailto:anudeep.bonagiri@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://cruzemaps.com"><img src="https://img.shields.io/badge/Cruze-000000?style=for-the-badge&logo=rocket&logoColor=white" alt="Cruze" /></a>
<img src="https://komarev.com/ghpvc/?username=anudeep-bonagiri&label=Profile%20views&color=36BCF7&style=for-the-badge" alt="views" />

</div>

---

## 👋 About

I build agentic AI systems, then measure whether they actually work. Most of what's pinned below ships with an evaluation harness, an architecture write-up, or both. I would rather show a retrieval score that dropped than a demo that always wins.

- 🚀 **Founder & CEO @ Cruze** · next-gen transportation and logistics infrastructure
- 🧠 **Researcher @ CARE AI Lab** · LLM hallucination behavior and RAG reliability
- 🏆 **Grand Prize** · $35,000 Draper Data Science Business Plan Competition (April 2026)
- 🌍 **Global Finalist** · Red Bull Basement, top 0.4% of 15,000+ applicants
- 🥈 **2nd Place** · Durable Agents Hack Day, San Francisco (RevokeGraph, December 2026)
- 🏁 **1st Place** · Code Quantum Hackathon (Runner Copilot, F1 telemetry analyzer)
- 📫 **Open to AI/ML and software engineering internships**

---

## 🔭 Featured Work

| Project | What it is |
| :--- | :--- |
| **[RevokeGraph](https://github.com/anudeep-bonagiri/revokegraph)** | When someone gets phished, it finds every shared key they could read and replaces each one, and it finishes even if the agent is **killed halfway**. One durable workflow with idempotent writes, tested by killing the run at all 20 write steps. 2nd place at Durable Agents Hack Day. [Live demo](https://revokegraph.vercel.app) |
| **[Interview Insight Search](https://github.com/anudeep-bonagiri/interview-insight-search)** `MIT` | Semantic search and grounded synthesis over interview transcripts. Hybrid BM25 + embedding retrieval with Reciprocal Rank Fusion, timestamp-level citations, and a labeled eval set (recall@k, MRR, nDCG) that **fails CI when retrieval quality regresses**. [Live demo](https://interview-insight-search.streamlit.app) |
| **[Provenance Guard](https://github.com/anudeep-bonagiri/provenance-guard)** `MIT` | AI-content provenance backend combining an LLM classifier, stylometry, and lexical signals. Conflict-aware confidence calibration and asymmetric thresholds avoid falsely accusing human writers, and every decision lands in a structured audit log with an appeal path. |
| **[Sync AI](https://github.com/anudeep-bonagiri/self-healing-network)** `MIT` | Self-healing network intelligence that detects anomalies, predicts failures, and autonomously remediates them through multi-agent reasoning over live telemetry. Built at HackUTD 2025. |
| **[AetherVision](https://github.com/anudeep-bonagiri/aethervision)** `MIT` | Local multimodal vision workbench running Florence-2, Depth Anything V2, and CLIP on Apple Silicon GPU (MPS) behind one FastAPI inference server, with an interactive dashboard. |
| **[NeuroSync](https://github.com/anudeep-bonagiri/neuroSync)** `MIT` | Neuroscience research platform pairing LLM-generated persona insights with interactive 3D neural connectivity visualization (FastAPI + Next.js + Llama 3). |
| **[GrowFi](https://github.com/anudeep-bonagiri/growfi)** `MIT` | Gamified financial-literacy platform with goal tracking, progression mechanics, and microcredit scoring. React/TypeScript + Node/Express, built at HackRice 15. |

**Also built:** [TakeMeter](https://github.com/anudeep-bonagiri/takemeter) (fine-tuned DistilBERT classifier with baselines and ablations) · [DJ Agent](https://github.com/anudeep-bonagiri/dj-agent) (agentic RAG with tool calling) · [Lyra](https://github.com/anudeep-bonagiri/lyra-f1-dashboard) (live F1 telemetry + LLM commentary) · [pathCopier](https://github.com/anudeep-bonagiri/pathCopier) (macOS Finder Quick Action)

---

## 🌱 Open Source

I publish my work under open licenses and keep it documented, tested, and reproducible.

- **[pathCopier](https://github.com/anudeep-bonagiri/pathCopier)** `MIT` · macOS Finder Quick Action that copies any file's git-root-relative path. Shipped as a signed Service, released v1.0.0.
- **[Interview Insight Search](https://github.com/anudeep-bonagiri/interview-insight-search)** `MIT` · retrieval pipeline with a labeled eval harness that gates CI, so a drop in recall@k breaks the build.
- **[AetherVision](https://github.com/anudeep-bonagiri/aethervision)** `MIT` · one FastAPI server that unifies three local vision models behind a single API.

**Contributions to other projects:** [eGEOagents PR #7](https://github.com/mverab/eGEOagents/pull/7) (merged) added markdown frontmatter isolation and an HTML export pipeline to a generative-engine-optimization toolkit.

---

## 🛠️ Tech Stack

<div align="center">

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=node.js&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Java](https://img.shields.io/badge/Java-007396?style=for-the-badge&logo=openjdk&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

</div>

- **AI/ML** · RAG and hybrid retrieval, agentic frameworks and tool calling, multi-agent systems, transformer fine-tuning, local multimodal inference (MPS/CUDA), retrieval evaluation (recall@k, MRR, nDCG)
- **Systems** · real-time telemetry pipelines, REST API design, SQL/Postgres, Docker, CI with GitHub Actions

---

## 📊 GitHub Activity

<div align="center">

<img height="165" src="https://github-readme-stats.vercel.app/api?username=anudeep-bonagiri&show_icons=true&include_all_commits=true&count_private=true&rank_icon=github&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=36BCF7&icon_color=36BCF7" alt="stats" />
<img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=anudeep-bonagiri&layout=compact&langs_count=8&theme=tokyonight&hide_border=true&bg_color=0D1117&title_color=36BCF7" alt="top langs" />

<img width="60%" src="https://streak-stats.demolab.com?user=anudeep-bonagiri&theme=tokyonight&hide_border=true&background=0D1117&ring=36BCF7&fire=36BCF7&currStreakLabel=36BCF7" alt="streak" />

</div>

---

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/anudeep-bonagiri/anudeep-bonagiri/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/anudeep-bonagiri/anudeep-bonagiri/output/github-snake.svg" />
  <img src="https://raw.githubusercontent.com/anudeep-bonagiri/anudeep-bonagiri/output/github-snake.svg" alt="snake animation over contribution graph" width="98%" />
</picture>

<br/>

⚡ Formula 1 fan. If it isn't O(1) latency, it's a slow pit stop. 🏎️

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=6,11,20&height=120&section=footer" width="100%" alt="footer" />

</div>
