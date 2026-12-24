<!-- ═════════════════════════════ HEADER ═════════════════════════════ -->
<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F2027,50:203A43,100:00BFFF&height=210&section=header&text=Mohamed%20El%20Shrbeny&fontSize=52&fontColor=ffffff&fontAlignY=36&desc=RL%20Environments%20%E2%80%A2%20Agent%20Evaluation%20%E2%80%A2%20LLM%20Post-Training&descSize=18&descAlignY=58&animation=fadeIn" width="100%" alt="Mohamed El Shrbeny" />
</p>

<p align="center">
  <a href="https://github.com/mahmedahmed3355">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=2800&pause=900&color=00BFFF&center=true&vCenter=true&width=760&lines=I+build+tasks+that+terminal+agents+cannot+cheat.;Then+I+train+agents+on+them.;Harbor+%E2%80%A2+Terminal-Bench+%E2%80%A2+TRL+%E2%80%A2+GRPO+%E2%80%A2+Docker;Can+an+agent+compose+skills+it+learned+apart%3F" alt="Typing intro" />
  </a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/mohamed-ahmed-687209383/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:ML_mohamed_ahmed_87@outlook.com"><img src="https://img.shields.io/badge/Email-0078D4?style=flat-square&logo=microsoftoutlook&logoColor=white" alt="Email" /></a>
  <a href="https://orcid.org/0009-0001-3342-7233"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=flat-square&logo=orcid&logoColor=white" alt="ORCID" /></a>
  <a href="https://huggingface.co/mohamed12ahmed"><img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat-square&logo=huggingface&logoColor=black" alt="Hugging Face" /></a>
  <img src="https://komarev.com/ghpvc/?username=mahmedahmed3355&style=flat-square&color=00BFFF&label=profile+views" alt="Profile views" />
  <img src="https://img.shields.io/badge/status-open_to_opportunities-2ea44f?style=flat-square" alt="Open to opportunities" />
</p>

---

### 👋 About

I work on the part of agent training that decides whether the training means anything: **the tasks and
the rewards.** I build long-horizon terminal tasks for AI coding agents, attack their verifiers until
shortcuts score zero, and use them to train and evaluate agents with RL.

```yaml
focus:     [RL environments for terminal agents, agent evaluation, LLM post-training]
question:  "Can an agent that learned CUDA + PyTorch and FastAPI + Redis apart solve them together?"
stack:     [Python, PyTorch, TRL, vLLM, Docker, Kubernetes, CUDA, FastAPI]
now:       building CrossStack-Bench tasks → first GRPO run on a held-out compositional split
```

---

### 🔬 Current work: one system, three repos

```mermaid
flowchart LR
    CS["<b>CrossStack-Bench</b><br/>multi-domain tasks<br/>milestones · compositional split"] -->|train + dev| F
    F["<b>forge-rl</b><br/>validate → audit → run → train<br/>TRL SFT · DPO · GRPO"] -->|held-out eval| AC
    AC["<b>ai-code-evaluation-benchmarks</b><br/>38 hard single-domain tasks<br/>never trained on"]
    F -->|audit every task| CS
    F -->|audit every task| AC
```

<table>
<tr>
<td width="33%" valign="top">

#### ⚒️ [forge-rl](https://github.com/mahmedahmed3355/forge-rl)
Workbench for Harbor / Terminal-Bench tasks: **prove a task can be trusted as a reward**, run any agent in
a Docker container per episode, train with TRL, report what changed.

- 6 shortcut probes + oracle and no-op checks
- milestone rewards (`mean` · `gated` · `all`)
- training variants that start mid-task
- compositional train/test split checks
- CI: lint, tests, Docker, training smoke

<img src="https://img.shields.io/github/stars/mahmedahmed3355/forge-rl?style=flat-square&color=00BFFF" alt="stars" /> <img src="https://img.shields.io/badge/license-Apache--2.0-blue?style=flat-square" alt="license" />

</td>
<td width="33%" valign="top">

#### 🧩 [CrossStack-Bench](https://github.com/mahmedahmed3355/CrossStack-Bench)
Long tasks that cross layers of a system (GPU code, training, backend, caches, deployment). One score per
milestone, and a test split of **domain combinations never seen together in training**.

- built for RL training, not only eval
- every task validated + audited in CI
- canary strings against contamination
- early: tasks being added

<img src="https://img.shields.io/github/stars/mahmedahmed3355/CrossStack-Bench?style=flat-square&color=00BFFF" alt="stars" /> <img src="https://img.shields.io/badge/status-early-orange?style=flat-square" alt="status" />

</td>
<td width="33%" valign="top">

#### 🎯 [AI Code Evaluation Benchmarks](https://mahmedahmed3355.github.io/ai-code-evaluation-benchmarks)
38 hard Terminal-Bench–style tasks: CUDA, distributed training, Kubernetes, backend, data engineering,
algorithms, Arabic NLP.

- oracle = 1, no-op = 0 on every task
- **35 / 36 CPU tasks robust** against all shortcut probes ([report](https://github.com/mahmedahmed3355/ai-code-evaluation-benchmarks/blob/main/results/forge-audit.md))
- held out: never used for training

<img src="https://img.shields.io/github/stars/mahmedahmed3355/ai-code-evaluation-benchmarks?style=flat-square&color=00BFFF" alt="stars" /> <img src="https://img.shields.io/badge/tasks-38-blueviolet?style=flat-square" alt="tasks" />

</td>
</tr>
</table>

---

### 🏆 Achievements

| | |
|:---:|:---|
| 🥇 | **LILTBench Hackathon** (Lilt × AI Collective): authored 3 Arabic evaluation tasks (Easy → Very Hard) for a 92-task multilingual LLM benchmark; one task scored a **perfect 15 / 15**. Team rank #6 of 7. [Leaderboard](https://github.com/lilt/liltbench-tasks-public/blob/main/LEADERBOARD.md) |
| 🛡️ | **Shortcut audit of a 38-task agent benchmark**: 6 non-solutions run against every CPU task on GitHub Actions; 35 / 36 robust, one partial-credit leak found (14% for an empty `{}`), and one bug found and fixed in the audit tool itself. |
| 📄 | **3 publications** on Zenodo (computer vision: plant disease classification, cutting-technique assessment, ball tracking). |
| ✅ | **Micro1 certified**: passed Micro1's AI technical evaluation and joined its vetted talent pool. |

<details>
<summary><b>📜 Micro1 certificate</b></summary>
<br />
<p align="center"><img src="micro1_certificate.png" alt="Micro1 certificate" width="520" /></p>
</details>

---

### 🧠 What I work with

<table>
<tr><td><b>RL & post-training</b></td><td>
<img src="https://img.shields.io/badge/TRL-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
<img src="https://img.shields.io/badge/GRPO_·_DPO_·_SFT-555?style=flat-square" />
<img src="https://img.shields.io/badge/LoRA_·_QLoRA-555?style=flat-square" />
<img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" />
<img src="https://img.shields.io/badge/Transformers-FFD21E?style=flat-square&logo=huggingface&logoColor=black" />
</td></tr>
<tr><td><b>Agent evaluation</b></td><td>
<img src="https://img.shields.io/badge/Harbor-0F2027?style=flat-square" />
<img src="https://img.shields.io/badge/Terminal--Bench-0F2027?style=flat-square&logo=gnubash&logoColor=white" />
<img src="https://img.shields.io/badge/Deterministic_verifiers-555?style=flat-square" />
<img src="https://img.shields.io/badge/Anti--cheat_auditing-555?style=flat-square" />
</td></tr>
<tr><td><b>Serving & GPU</b></td><td>
<img src="https://img.shields.io/badge/vLLM-FF9D00?style=flat-square" />
<img src="https://img.shields.io/badge/CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white" />
<img src="https://img.shields.io/badge/DDP_·_FSDP-555?style=flat-square" />
<img src="https://img.shields.io/badge/Triton_Inference-76B900?style=flat-square&logo=nvidia&logoColor=white" />
</td></tr>
<tr><td><b>Infrastructure</b></td><td>
<img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" />
<img src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white" />
<img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white" />
<img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" />
<img src="https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white" />
<img src="https://img.shields.io/badge/PostgreSQL-336791?style=flat-square&logo=postgresql&logoColor=white" />
</td></tr>
<tr><td><b>Applied ML</b></td><td>
<img src="https://img.shields.io/badge/RAG_·_Agents-1C3C3C?style=flat-square&logo=langchain&logoColor=white" />
<img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" />
<img src="https://img.shields.io/badge/Detection_·_Segmentation_·_OCR-555?style=flat-square" />
</td></tr>
</table>

---

### 📄 Publications

| Title | Link |
|:---|:---:|
| Paddy Leaf Disease Classification using Enhanced CoAtNet + MobileNetV2 | [Zenodo](https://zenodo.org/doi/10.5281/zenodo.17068685) |
| AI-Powered Assessment of Vegetable Cutting Techniques | [DOI](https://doi.org/10.5281/zenodo.17566233) |
| YOLO + Kalman Filter for Tennis Ball Tracking | [DOI](https://doi.org/10.5281/zenodo.17142022) |

---

<details>
<summary><b>🗂️ More projects (LLM apps, computer vision, competitions)</b></summary>
<br />

| Project | What it is | Link |
|:---|:---|:---:|
| AgentForge-Bench | Agent tasks wrapped for Gymnasium & OpenEnv | [GitHub](https://github.com/mahmedahmed3355/AgentForge-Bench) |
| RLHF Notebooks | RLHF implementation notebooks | [GitHub](https://github.com/mahmedahmed3355/RLHF_notebooks) |
| Recommendation System | LLM + RAG + CV pipeline | [GitHub](https://github.com/mahmedahmed3355/AI_Recommandiation_System) |
| Medical Imaging Diagnosis Agent | Streamlit + LLM + CV | [GitHub](https://github.com/mohamed12ahmed/medical_imaging_agent) |
| Medical Image Chatbot | RAG + ChromaDB | [GitHub](https://github.com/mahmedahmed3355/Medical_chatbot_RAG) |
| AI News Agent Team | Multi-agent educational content generator | [GitHub](https://github.com/mahmedahmed3355/News_Research-AI) |
| Text-to-MySQL | English / Arabic text to executable MySQL | [GitHub](https://github.com/mahmedahmed3355/Text-to-MySQL-Queries) |
| Multimodal Remote Sensing | GeoCLIP & Flamingo on satellite imagery | [GitHub](https://github.com/mahmedahmed3355/Multimodal-RemoteSensing-Understanding) |
| Attention in CV | Attention techniques for computer vision | [GitHub](https://github.com/mahmedahmed3355/attention-in-cv) |
| AI Image Restoration | Denoising & super-resolution | [Hugging Face](https://huggingface.co/spaces/mohamed12ahmed/Restormer_Santi) |
| OCR Scanner | Multi-page scan to PDF with Tesseract | [Hugging Face](https://huggingface.co/spaces/mohamed12ahmed/OCRscanFix) |
| CAMELYON17 | Breast cancer detection with deep learning | [GitHub](https://github.com/mahmedahmed3355/CAMELYON17-Breast-Cancer-Detection) |
| CGIAR Root Volume | Root volume from plant images, multi-modal | [GitHub](https://github.com/mahmedahmed3355/CGIAR-Root-Volume-Estimation-Challenge) |
| Zindi Flood Mapping | Flood-affected areas in South Africa | [GitHub](https://github.com/mahmedahmed3355/ZINDI--Mapping-Floods-in-South-Africa) |
| Smart Hotel Reservation | LightGBM + OCR agent | [GitHub](https://github.com/mahmedahmed3355/Smart-Hotel-Reservation-System-AI-Powered) |
| AI Bubble Sheet | OpenCV + LSD edge detection + Flutter | [GitHub](https://github.com/mahmedahmed3355/Bubble-Sheet-with-Flutter) |
| AI Music Composer | End-to-end on K8s, Jenkins, GCP | [GitHub](https://github.com/mahmedahmed3355/-AI-Music-Composer-) |

</details>

---

### 📈 Activity

<p align="center">
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=mahmedahmed3355&bg_color=0D1117&color=00BFFF&line=00BFFF&point=FFFFFF&area=true&area_color=00BFFF&hide_border=true" width="100%" alt="Contribution graph" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=mahmedahmed3355&theme=tokyonight&hide_border=true&background=0D1117&ring=00BFFF&fire=00BFFF&currStreakLabel=00BFFF" alt="GitHub streak" />
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/mahmedahmed3355/mahmedahmed3355/output/snake-dark.svg" />
    <img src="https://raw.githubusercontent.com/mahmedahmed3355/mahmedahmed3355/output/snake.svg" alt="Contribution snake" />
  </picture>
</p>

---

### 📬 Contact

📧 [ML_mohamed_ahmed_87@outlook.com](mailto:ML_mohamed_ahmed_87@outlook.com) ·
💼 [LinkedIn](https://www.linkedin.com/in/mohamed-ahmed-687209383/) ·
🧾 [ORCID](https://orcid.org/0009-0001-3342-7233) ·
🧠 [Blog](https://deeplearning4computervision.blogspot.com/) ·
🌐 [Turing profile](https://matching.turing.com/developer-resume-preview/5a6633e073a587a1308830e22e25c3476db9225542b473) ·
🧮 [LeetCode](https://leetcode.com/u/mohamed2236945/)

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:00BFFF,50:203A43,100:0F2027&height=110&section=footer" width="100%" alt="" />
</p>
