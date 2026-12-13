<!-- ============ HEADER BANNER ============ -->
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f2027,50:203a43,100:2c5364&height=220&section=header&text=Chede%20Janakiram&fontSize=52&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=AI%20Engineer%20%7C%20Generative%20AI%20%7C%20RAG%20%26%20Agentic%20Systems&descSize=18&descAlignY=60" alt="Banner" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&pause=1100&color=00C2FF&center=true&vCenter=true&width=760&lines=Building+LLM+apps+with+RAG+%26+LangGraph;Agentic+RAG+%7C+Self-Correcting+Retrieval;Turning+intelligent+models+into+reliable+software;Open+to+AI+Engineer+roles+%F0%9F%9A%80" alt="Typing SVG" />
</a>

<br/>

![Profile Views](https://komarev.com/ghpvc/?username=Janakiram-ch2004&label=Profile%20views&color=0e75b6&style=flat)
![Status](https://img.shields.io/badge/Status-Open%20to%20Work-2ea44f?style=flat)
![Location](https://img.shields.io/badge/Hyderabad-Open%20to%20Relocation-blue?style=flat)

<a href="https://www.linkedin.com/in/chede-janakiram-4202a8421"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:dasaradhajanakiramchede@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>
<a href="https://github.com/Janakiram-ch2004"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" /></a>

</div>

---

## 👋 Hi, I'm Janakiram

**AI Engineer** focused on **Generative AI, LLM applications, RAG and Agentic AI**. I build AI apps that actually *work end to end*: ingestion, retrieval, reasoning, citations, auth and a UI on top.

- 🧠 Built an **Enterprise Multimodal RAG Assistant** (FastAPI + React + ChromaDB + Groq)
- 🤖 Built an **Agentic RAG Assistant** with a **9-node LangGraph** workflow, query routing and **Corrective RAG (CRAG)**
- 🔬 Trained a **U-Net** model that reached **95% pixel-level segmentation accuracy** on biomedical images
- 🎓 B.Com in Computer Applications (**GPA 8.2 / 10**) + 6-month AI/ML & Data Science training at **VCube Software Solutions**
- 📜 Certified: **NVIDIA** (AI for All: From Basics to GenAI Practice), **Simplilearn** (ML using Python), **HP LIFE** (Data Science & Analytics, AI)
- 🌱 Currently exploring: **MCP servers, LoRA / QLoRA fine-tuning, multimodal RAG**
- 💬 Ask me about: **RAG, LangGraph, AI agents, FastAPI, NLP, Deep Learning**

---

## 🚀 Featured Projects

| Project | What it does | Stack |
|---|---|---|
| 🏢 **[Enterprise Multimodal RAG Assistant](https://github.com/Janakiram-ch2004/enterprise-rag-chatbot)** | Full-stack document Q&A over **PDF, DOCX, TXT and images** with OCR, streaming answers and clickable citations. Private + company-wide knowledge bases, JWT auth, admin dashboard, audit logs. | `Python` `FastAPI` `React` `ChromaDB` `SQLite` `Groq` `EasyOCR` |
| 🤖 **[Agentic RAG Assistant](https://github.com/Janakiram-ch2004/sourcemindAI)** | **9-node LangGraph** agent. An LLM router picks *document RAG*, *tool-calling agent* or *direct answer*. **CRAG** grader falls back to live web search when documents are not enough. | `LangGraph` `LangChain` `Groq` `Streamlit` `Python` |
| 🔬 **[Biomedical Nuclei Segmentation](https://github.com/Janakiram-ch2004/biomedical-unet-streamlit)** | U-Net encoder-decoder with skip connections on the Data Science Bowl dataset. **95% pixel-level accuracy.** | `TensorFlow` `Keras` `OpenCV` `NumPy` |
| 📊 **[Customer Churn Prediction](https://github.com/Janakiram-ch2004/customer-churn-prediction)** | Deep learning web app predicting telecom customer churn with a Scikit-learn preprocessing pipeline (`ColumnTransformer`) and an interactive Streamlit UI. | `TensorFlow` `Scikit-learn` `Streamlit` `Pandas` |

<details>
<summary><b>🏢 Enterprise Multimodal RAG Assistant: highlights</b></summary>

- Ingestion for **PDF, DOCX, TXT and image files**, with **EasyOCR** for scanned content
- **BGE-small** embeddings + **ChromaDB** vector search
- **Groq LLMs** with **query planning** and **real-time streaming**
- Answers are grounded in context with **clickable document citations**
- Isolated **private vs company-wide** knowledge bases (SQLite-backed)
- **JWT + bcrypt** authentication, admin dashboard, session management, audit logs, real-time notifications

</details>

<details>
<summary><b>🤖 Agentic RAG Assistant: highlights</b></summary>

- **9-node LangGraph** workflow with an **LLM router** and **3 routes**
- **Corrective RAG (CRAG):** an LLM grader checks retrieved chunks and triggers **live web search** when they are insufficient
- **3 custom tools:** weather API, math evaluator, web search (top 5 results as JSON), driven by an evidence-first agent prompt
- **Source citation engine:** file name + page number for documents, clickable URLs for web answers
- **Token-budget optimized:** router and grader capped at **10 output tokens**
- Persistent memory, streaming Streamlit UI, multi-chat history, PDF / DOCX / TXT upload

</details>

### 🧭 How the Agentic RAG flow works (simplified)

```mermaid
flowchart LR
    Q([User Query]) --> R{LLM Router}
    R -->|Document RAG| RET["Retrieve chunks"]
    R -->|Tool agent| T["Weather / Math / Web Search tools"]
    R -->|Direct answer| D["Answer directly"]
    RET --> G{LLM Grader}
    G -->|Relevant| A["Generate answer"]
    G -->|Insufficient| W["Live web search"]
    W --> A
    T --> A
    D --> A
    A --> C["Answer with source citations"]
```

---

## 🧠 AI & Generative AI

![Generative AI](https://img.shields.io/badge/GENERATIVE%20AI-5B2EE5?style=for-the-badge)
![LLMs](https://img.shields.io/badge/LLMS-000000?style=for-the-badge)
![RAG](https://img.shields.io/badge/RAG-FF6F00?style=for-the-badge)
![Agentic RAG](https://img.shields.io/badge/AGENTIC%20RAG-7C4DFF?style=for-the-badge)
![CRAG](https://img.shields.io/badge/CORRECTIVE%20RAG-E91E63?style=for-the-badge)
![LangChain](https://img.shields.io/badge/LANGCHAIN-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LANGGRAPH-0B6E4F?style=for-the-badge)
![Prompt Engineering](https://img.shields.io/badge/PROMPT%20ENGINEERING-1565C0?style=for-the-badge)
![Embeddings](https://img.shields.io/badge/EMBEDDINGS-6A5ACD?style=for-the-badge)
![ChromaDB](https://img.shields.io/badge/CHROMADB-FF5A5F?style=for-the-badge)
![Groq](https://img.shields.io/badge/GROQ%20API-F55036?style=for-the-badge)
![MCP](https://img.shields.io/badge/MCP%20SERVERS-00897B?style=for-the-badge)
![LoRA](https://img.shields.io/badge/LORA%20%2F%20QLORA-8E24AA?style=for-the-badge)

## 🛠️ Tech Stack

**💻 Languages & Data**

![Python](https://img.shields.io/badge/PYTHON-3776AB?style=for-the-badge&logo=python&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Pandas](https://img.shields.io/badge/PANDAS-150458?style=for-the-badge&logo=pandas&logoColor=white)
![NumPy](https://img.shields.io/badge/NUMPY-013243?style=for-the-badge&logo=numpy&logoColor=white)
![Matplotlib](https://img.shields.io/badge/MATPLOTLIB-11557C?style=for-the-badge)
![Seaborn](https://img.shields.io/badge/SEABORN-3F7F9F?style=for-the-badge)

**🤖 ML / Deep Learning / NLP**

![TensorFlow](https://img.shields.io/badge/TENSORFLOW-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)
![Keras](https://img.shields.io/badge/KERAS-D00000?style=for-the-badge&logo=keras&logoColor=white)
![PyTorch](https://img.shields.io/badge/PYTORCH-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/SCIKIT--LEARN-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![OpenCV](https://img.shields.io/badge/OPENCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-154F5B?style=for-the-badge)
![CNN](https://img.shields.io/badge/ANN%20%7C%20CNN%20%7C%20U--NET%20%7C%20RNN-455A64?style=for-the-badge)

**⚙️ Backend, Frontend & Deployment**

![FastAPI](https://img.shields.io/badge/FASTAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/REACT-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Streamlit](https://img.shields.io/badge/STREAMLIT-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLITE-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)
![Docker](https://img.shields.io/badge/DOCKER-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Git](https://img.shields.io/badge/GIT-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GITHUB-181717?style=for-the-badge&logo=github&logoColor=white)
![pytest](https://img.shields.io/badge/PYTEST-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)

---

## 🗺️ AI Engineering Focus

```text
AI Engineering
 │
 ├── LLM Applications
 │     ├── Prompt Engineering
 │     ├── Tool / Function Calling
 │     └── Conversational Memory
 │
 ├── RAG Systems
 │     ├── Document Ingestion + OCR
 │     ├── Embeddings (BGE-small)
 │     ├── Vector Search (ChromaDB)
 │     ├── Corrective RAG (CRAG)
 │     └── Source Citations
 │
 ├── Agentic AI
 │     ├── LangGraph Workflows
 │     ├── LLM Routing
 │     └── Multi-tool Agents
 │
 ├── Deep Learning & Computer Vision
 │     ├── U-Net Segmentation (95% accuracy)
 │     └── ANN / CNN / RNN
 │
 └── Production AI
       ├── FastAPI + React / Streamlit
       ├── JWT Auth, Audit Logs
       └── Docker, Git, pytest
```

---

## 💼 Experience

| Role | Company | Period |
|---|---|---|
| 🤖 **AI/ML with Data Science Intern / Trainee** | VCube Software Solutions | Mar 2026 – Nov 2026 |
| 📊 **Business Intelligence Intern** | YR Technologies, Visakhapatnam | Feb 2025 – Apr 2025 |

**At VCube:** built ANN and U-Net models, worked on NLP (preprocessing, tokenization, text classification), and developed and deployed LLM apps using **RAG, LangChain, LangGraph, ChromaDB, FastAPI and Streamlit**.

## 🎓 Education & Certifications

| | |
|---|---|
| 🎓 **B.Com in Computer Applications** | Mrs. A.V.N. College, Visakhapatnam · Aug 2023 – Apr 2026 · **GPA 8.2 / 10** |
| 🏅 **AI for All: From Basics to GenAI Practice** | NVIDIA · Dec 2026 |
| 🏅 **Machine Learning using Python** | Simplilearn |
| 🏅 **Data Science & Analytics** · **Artificial Intelligence** | HP LIFE |

---

## 🌐 Live Portfolio

<div align="center">

**See my Agentic RAG routing as an interactive demo:** [janakiram-ch2004.github.io](https://janakiram-ch2004.github.io)

</div>

---

## 🐍 Contribution Snake

<div align="center">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Janakiram-ch2004/Janakiram-ch2004/output/github-snake-dark.svg" />
  <img alt="Contribution snake" src="https://raw.githubusercontent.com/Janakiram-ch2004/Janakiram-ch2004/output/github-snake.svg" />
</picture>
</div>

---

## 📊 GitHub Stats

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=Janakiram-ch2004&show_icons=true&theme=tokyonight&hide_border=true&count_private=true" />
<img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Janakiram-ch2004&layout=compact&theme=tokyonight&hide_border=true" />

<img src="https://streak-stats.demolab.com?user=Janakiram-ch2004&theme=tokyonight&hide_border=true" />

</div>

---

## 🚀 Current Focus

<div align="center">

**Building production-ready AI applications with LLMs, RAG, LangGraph and FastAPI.**

*Turning intelligent models into reliable, real-world software.*

📫 **Let's connect:** [dasaradhajanakiramchede@gmail.com](mailto:dasaradhajanakiramchede@gmail.com) · [LinkedIn](https://www.linkedin.com/in/chede-janakiram-4202a8421)

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:2c5364,50:203a43,100:0f2027&height=120&section=footer" />

</div>
