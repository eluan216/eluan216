<div align="center">

<a href="https://eluan216.github.io/eluanthegenius/">
  <img src="assets/header.svg" alt="Oguma Eluanatein Odo — AI/ML engineer and biomedical technologist: ECG beats to C++20 edge inference" width="100%" />
</a>

**[Portfolio](https://eluan216.github.io/eluanthegenius/)** &nbsp;·&nbsp; **[X / Twitter](https://x.com/OgumaEluanafl1)** &nbsp;·&nbsp; **[LinkedIn](https://www.linkedin.com/in/eluanatein-oguma-5552571b6/)** &nbsp;·&nbsp; **[Medium](https://medium.com/@ogumaeluan)**

</div>

## 👋 Hi, I'm Oguma

I'm an **AI/ML engineer and biomedical technologist** (B.Sc. Biomedical Technology, University of Port Harcourt) based in **Port Harcourt, Nigeria**. I build **machine learning systems** across signals, imaging and edge devices: a **C++20 inference engine**, **ECG arrhythmia classification** with patient-held-out evaluation, a **DICOM/NIfTI 3D CT viewer**, **RAG pipelines**, and **predictive-maintenance** analytics.

My rule: **publish the numbers, including the ones that make my own model look bad.** In my ECG benchmark the CNN lost to Random Forest baselines. In NeuralForge a plain logistic-regression baseline beat my C++ MLP. I keep both results in the READMEs.

> 🩺 Medical-adjacent repos are research and portfolio demonstrations. They are **not medical devices** and not for clinical decisions.

## 🎯 Focus areas

| | What I build | Tools I reach for |
|---|---|---|
| 🧠 **AI / Machine Learning** | Reproducible model comparison, honest baselines, RAG assistants | Python · PyTorch · scikit-learn · LangChain · FAISS · MLflow |
| ⚙️ **C++20 & Edge Systems** | Small, inspectable CPU inference and local learning | C++20 · C11 API · CMake · AVX2 / NEON · GitHub Actions |
| 🫀 **Biomedical Tech** | ECG beat classification, CT volume pipelines | MIT-BIH · DICOM / NIfTI · Three.js · FastAPI |
| 🏭 **Data Engineering & Analytics** | Sensor DSP, predictive maintenance, SQL-ready pipelines | SciPy · pandas · SQL · Docker · Streamlit |
| 🤖 **Robotics** | Exploring robotics and embedded intelligence | C++ · Python |

## 🚀 Featured projects

| Project | What it does | Verified highlights |
|---|---|---|
| **[NeuralForge](https://github.com/eluan216/NeuralForge)**<br/>`C++20` | Lightweight **AI inference engine** and local-learning runtime for CPU-only Linux and edge gateways, with a C11-compatible API and CLI | Guarded AVX2, AArch64 NEON and scalar kernels · resumable Adam training · controlled model updates with rollback · **94.20% test accuracy / 94.14% macro-F1** on participant-held-out UCI HAR (logistic-regression baseline: 95.11%, reported as is) · CI on GCC, Clang and native ARM64 |
| **[ECG Arrhythmia Detection](https://github.com/eluan216/ecg-arrhythmia-detection)**<br/>`Python` · [**live demo**](https://ecg-arrhythmia-detection.vercel.app) | Patient-held-out **ECG arrhythmia classification** on MIT-BIH: Random Forest vs 1D-CNN, FastAPI, Docker, MLflow, CI | Macro-F1 on unseen patients: **RF 35.66% · RF + RR 37.28% · CNN 30.52%**. Minority classes stay weak and the repo says so · noise test on NSTDB, transfer test on 75 INCART records · research only |
| **[3D CT Scan Explorer](https://github.com/eluan216/3d-ct-scan-explorer)**<br/>`Python` · `Next.js` · `Three.js` | **Medical-imaging pipeline**: DICOM or NIfTI → validated canonical volume → meshes (GLB) → interactive 3D viewer | Format-agnostic `CanonicalVolume` contract · explicit ERROR / WARNING / INFO validation · synced axial / coronal / sagittal slices beside 3D organs |
| **[LocalCodeGraph](https://github.com/eluan216/LocalCodeGraph)**<br/>`Python` | Offline, budget-aware **code-graph retrieval** for local coding agents (AST + SQLite + BM25 + optional dense search) | Evaluated on all 23 SWE-bench Lite dev tasks under equal context budgets: **tied BM25 on changed-file hits (11/23)**. Gemma 4 E2B pilot on a free T4: 10 parser-accepted patches with graph context vs 4 with BM25 |
| **[Elite Data Intelligence](https://github.com/eluan216/Elite-Data-Intelligence)**<br/>`TypeScript` · [**live site**](https://web-app-flame-nu.vercel.app) | Consulting site, browser-local **CSV workbench** and a bring-your-own-key **AI agent workspace** | 15 specialist agent roles on your own OpenAI, Anthropic or Gemini key · CSV profiling and charts that run entirely in the browser · CI + MIT license |
| **[Industrial IoT Analytics](https://github.com/eluan216/industrial-iot-analytics)**<br/>`Python` | **Sensor signal processing**, **predictive maintenance** and SQL asset-integrity audit | 5th-order zero-phase Butterworth filter · Random Forest failure classifier · runs offline on synthetic data |

<details>
<summary><b>More builds</b> (RAG, data apps, full-stack)</summary>
<br/>

| Project | What it is |
|---|---|
| [Galago](https://github.com/eluan216/galago) · [live](https://galago-swart.vercel.app) | Nigeria-focused digital-services marketplace: Next.js, TypeScript, Supabase, wallet + bill payments |
| [Bio-Doc AI](https://github.com/eluan216/bio-doc-ai) | Clinical-document **RAG** with LangChain, FAISS and Streamlit |
| [LLM Document Q&A](https://github.com/eluan216/llama-nlp-assistant) | Open-source **RAG** with Hugging Face models, FAISS and Streamlit |
| [AI Internship Agent](https://github.com/eluan216/ai-internship-agent) | Multi-source internship search with dedupe, explainable ranking and Precision@K evaluation |
| [Predictive Maintenance (Oil & Gas)](https://github.com/eluan216/predictive-maintenance-oil-gas) | Random Forest failure prediction with noise reduction |
| [Sales Performance Dashboard](https://github.com/eluan216/sales-performance-dashboard) | Python + SQL + Excel + Power BI retail analytics |
| [Portfolio site](https://github.com/eluan216/eluanthegenius) | Source of [eluan216.github.io/eluanthegenius](https://eluan216.github.io/eluanthegenius/) |

</details>

## 🧰 Tech stack

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,cpp,cmake,pytorch,sklearn,numpy,pandas,fastapi,flask,docker,githubactions,sqlite,nextjs,react,threejs,ts,supabase,vercel,linux&perline=10" alt="Python, C++, CMake, PyTorch, scikit-learn, NumPy, pandas, FastAPI, Flask, Docker, GitHub Actions, SQLite, Next.js, React, Three.js, TypeScript, Supabase, Vercel, Linux" />
</p>

## 📊 GitHub activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=eluan216&theme=tokyonight&hide_border=true&border_radius=10" />
    <img alt="eluan216 contribution streak" src="https://streak-stats.demolab.com/?user=eluan216&theme=default&hide_border=true&border_radius=10" height="150" />
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=eluan216&layout=compact&theme=tokyonight&hide_border=true&langs_count=6&card_width=400" />
    <img alt="eluan216 most used languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=eluan216&layout=compact&theme=default&hide_border=true&langs_count=6&card_width=400" height="150" />
  </picture>
</p>

## ✍️ Writing & contact

I write engineering teardowns on [**Medium (@ogumaeluan)**](https://medium.com/@ogumaeluan) and post on [**X (@OgumaEluanafl1)**](https://x.com/OgumaEluanafl1).

**Open to roles and collaborations** in ML engineering, applied AI, edge/embedded ML, and healthcare or industrial analytics.

[Portfolio](https://eluan216.github.io/eluanthegenius/) · [LinkedIn](https://www.linkedin.com/in/eluanatein-oguma-5552571b6/) · [X](https://x.com/OgumaEluanafl1) · [Medium](https://medium.com/@ogumaeluan) · [Email](mailto:ogumaeluan@gmail.com)

<sub>Topics: machine learning · AI inference engine · C++20 · ECG arrhythmia detection · medical imaging · DICOM · RAG · predictive maintenance · signal processing · FastAPI · PyTorch · biomedical engineering · Port Harcourt, Nigeria</sub>
