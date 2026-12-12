<div align="center">

<a href="https://eluan216.github.io/eluanthegenius/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/header-dark.svg" />
    <img src="assets/header-light.svg" alt="Oguma Eluanatein Odo. AI/ML, C++20, biomedical systems, Port Harcourt" width="100%" />
  </picture>
</a>

[Portfolio](https://eluan216.github.io/eluanthegenius/) · [X](https://x.com/OgumaEluanafl1) · [LinkedIn](https://www.linkedin.com/in/eluanatein-oguma-5552571b6/) · [Medium](https://medium.com/@ogumaeluan)

</div>

I'm Oguma, an AI/ML engineer in Port Harcourt, Nigeria. I studied Biomedical Technology at the University of Port Harcourt, and most of what I build sits close to that: ECG classification, CT imaging, and small models that run on a CPU.

I work mostly in Python and C++20. The project table below has the measured results, including the runs where my model came second to a simpler baseline.

The medical projects are research and portfolio demos. None of them is a medical device.

## Projects

| Project | What it is | Notes |
|---|---|---|
| [NeuralForge](https://github.com/eluan216/NeuralForge) (C++20) | Inference and local-learning runtime for CPU-only Linux and edge gateways. Has a C11-compatible API and a CLI. | 94.20% test accuracy on participant-held-out UCI HAR. A logistic-regression baseline got 95.11%. AVX2, NEON and scalar kernels. CI on GCC, Clang and ARM64. |
| [ECG Arrhythmia Detection](https://github.com/eluan216/ecg-arrhythmia-detection) (Python) · [demo](https://ecg-arrhythmia-detection.vercel.app) | Beat classification on MIT-BIH, with patients kept separate between train and test. Random Forest against a 1D-CNN, served with FastAPI and Docker. | Macro-F1 on unseen patients: RF 35.66%, RF with RR features 37.28%, CNN 30.52%. Also tested on NSTDB noise and 75 INCART records. |
| [3D CT Scan Explorer](https://github.com/eluan216/3d-ct-scan-explorer) (Python, Next.js, Three.js) | Turns DICOM or NIfTI CT studies into a validated volume and GLB meshes, then shows them in a 3D viewer. | Every later stage reads one canonical volume format. Axial, coronal and sagittal slices stay synced with the 3D view. |
| [LocalCodeGraph](https://github.com/eluan216/LocalCodeGraph) (Python) | Offline code retrieval for local coding agents. Python AST, SQLite, BM25 and optional dense search. | On 23 SWE-bench Lite dev tasks with the same context budget, it tied BM25 on changed-file hits (11/23 each). |
| [Elite Data Intelligence](https://github.com/eluan216/Elite-Data-Intelligence) (TypeScript) · [site](https://web-app-flame-nu.vercel.app) | My consulting site, plus a CSV workbench that runs in the browser and an agent workspace. | The workspace runs 15 agent roles on your own OpenAI, Anthropic or Gemini key. |
| [Industrial IoT Analytics](https://github.com/eluan216/industrial-iot-analytics) (Python) | Three scripts: sensor signal filtering, a Random Forest failure classifier, and a SQL calibration audit. | All three run offline on synthetic data. |

<details>
<summary>More builds</summary>
<br/>

| Project | What it is |
|---|---|
| [Galago](https://github.com/eluan216/galago) · [live](https://galago-swart.vercel.app) | Digital-services marketplace for Nigeria. Next.js, TypeScript, Supabase, with a wallet and bill payments. |
| [Bio-Doc AI](https://github.com/eluan216/bio-doc-ai) | Question answering over clinical PDFs. LangChain, FAISS, Streamlit. |
| [LLM Document Q&A](https://github.com/eluan216/llama-nlp-assistant) | Document Q&A and summarization with open Hugging Face models and FAISS. |
| [AI Internship Agent](https://github.com/eluan216/ai-internship-agent) | Pulls internship listings from several sources, removes duplicates and ranks them, with Precision@K measured. |
| [Predictive Maintenance (Oil & Gas)](https://github.com/eluan216/predictive-maintenance-oil-gas) | Random Forest failure prediction on process data. |
| [Sales Performance Dashboard](https://github.com/eluan216/sales-performance-dashboard) | Retail sales analysis in Python, SQL, Excel and Power BI. |
| [Portfolio site](https://github.com/eluan216/eluanthegenius) | Source for [eluan216.github.io/eluanthegenius](https://eluan216.github.io/eluanthegenius/). |

</details>

## Stack

Python, C++20, PyTorch, scikit-learn, NumPy, pandas, SciPy, FastAPI, Docker, SQLite, Next.js, Three.js, TypeScript, Supabase.

## Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=eluan216&theme=dark&hide_border=true" />
    <img alt="Contribution streak for eluan216" src="https://streak-stats.demolab.com/?user=eluan216&theme=default&hide_border=true" height="150" />
  </picture>
  &nbsp;
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=eluan216&layout=compact&theme=dark&hide_border=true&langs_count=6&card_width=400" />
    <img alt="Most used languages for eluan216" src="https://github-readme-stats.vercel.app/api/top-langs/?username=eluan216&layout=compact&theme=default&hide_border=true&langs_count=6&card_width=400" height="150" />
  </picture>
</p>

## Contact

I post write-ups of these projects on [Medium](https://medium.com/@ogumaeluan) and on [X](https://x.com/OgumaEluanafl1). I'm open to ML engineering and applied AI roles.

[Email](mailto:ogumaeluan@gmail.com) · [LinkedIn](https://www.linkedin.com/in/eluanatein-oguma-5552571b6/)
