<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:102a43,55:0e7490,100:14b8a6&height=220&section=header&text=Sajid%20Miya&fontSize=56&fontColor=ffffff&fontAlignY=38&desc=AI%20Engineer%20%7C%20Agentic%20Systems%20%7C%20Applied%20Research&descAlignY=60&fontAlign=50" alt="Sajid Miya — AI Engineer" width="100%" />

<a href="https://sajidmiya.com.np"><img src="https://img.shields.io/badge/Portfolio-sajidmiya.com.np-0f766e?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
<a href="mailto:miyasajid19@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
<a href="https://www.linkedin.com/in/sajidmiya/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/miyasajid19"><img src="https://img.shields.io/badge/GitHub-miyasajid19-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>

<br />

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=17&pause=1300&center=true&vCenter=true&width=850&lines=I+build+AI+systems+that+work+beyond+the+demo.;Agentic+workflows+%7C+RAG+%7C+LLM+evaluation;Reliable+backends+%7C+MCP+integrations+%7C+Local-first+AI;Researching+speech+and+pronunciation+assessment" alt="Animated introduction" />

</div>

---

## About

I'm an **AI / LLM Engineer** interested in turning modern AI research into dependable products. I design and build agentic applications, retrieval systems, evaluation pipelines, and the backend infrastructure that connects them.

- 🎓 **B.E. Computer Science**, Thapar Institute of Engineering & Technology (2023–2027)
- 🧠 **Focus:** agentic systems, advanced RAG, LLM evaluation, tool use, and multimodal AI
- 🔬 **Research:** HiPPA — hierarchical, multi-granularity pronunciation assessment using speech representations
- 🛠️ **Engineering:** Python, FastAPI, LangGraph, PostgreSQL, vector databases, and FastMCP
- 🌍 **Open to:** AI / LLM engineering opportunities in India, Nepal, and remote teams

> I build agentic systems that survive contact with production.

## Engineering focus

| Area | What I work on |
|---|---|
| **Agentic systems** | Stateful workflows, multi-agent orchestration, tool calling, human-in-the-loop execution, MCP |
| **Retrieval & knowledge** | RAG, hybrid search, BM25, vector retrieval, reranking, retrieval evaluation |
| **LLM quality** | Groundedness, faithfulness, answer relevance, regression testing, DeepEval, Ragas |
| **AI product engineering** | FastAPI services, authentication, multi-tenant systems, integrations, deployment |
| **Local-first AI** | Local inference, privacy-conscious workflows, user-controlled data, Ollama |

## Selected work

A selection of AI products, research, and developer infrastructure built end-to-end.

### 1. [SaviraCortex](https://github.com/miyasajid19/SaviraCortex-v0.1-Backend) — Evidence-aware AI workspace

A full-stack AI workspace for conversational assistance and document intelligence, built around retrieval and evidence-grounded generation.

- Document ingestion and retrieval pipelines
- Hybrid retrieval combining dense vectors and BM25, followed by reranking
- LangGraph orchestration and model-provider routing
- API gateway, authentication, and organization-oriented workflows

**Stack:** Python · FastAPI · LangGraph · Qdrant · PostgreSQL · Next.js

[Backend](https://github.com/miyasajid19/SaviraCortex-v0.1-Backend) · [Frontend](https://github.com/miyasajid19/SaviraCortex-Frontend) · [Portfolio](https://sajidmiya.com.np)

### 2. [SaviraNexus](https://github.com/miyasajid19/SaviraNexus) — Human-in-the-loop agent orchestration

An agent operations platform for coordinating autonomous workers and human operators across tasks, messages, and isolated development environments.

- Task coordination, operator-assistance workflows, and status updates
- Isolated development sandboxes and MCP-based tooling
- Redis-backed messaging and file exchange
- Interfaces for monitoring and managing agent work

**Stack:** Python · FastAPI · Redis · FastMCP · Daytona · Web applications

### 3. [SaviraNous](https://github.com/miyasajid19/SaviraNous) — Conversational AI tutor

A conversational learning application with document and web retrieval, persistent threads, and layered memory.

- PDF and web RAG with vector retrieval and cross-encoder reranking
- Persistent conversations, checkpoint restoration, and memory workflows
- Evaluation across 38 curated cases: **0.990 answer relevancy**, **0.978 faithfulness**, and **0.925 contextual recall**
- Multi-user workflows and administration interface

**Stack:** Python · FastAPI · PostgreSQL · FAISS · ChromaDB · DeepEval

[Backend](https://github.com/miyasajid19/SaviraNous) · [Frontend](https://github.com/miyasajid19/SaviraNous-frontend) · [Application](https://synapselearn.sajidmiya.com.np)

### 4. NexHire — AI-native hiring platform

An end-to-end recruitment product supporting candidate screening, matching, interview coordination, and hiring workflows.

- LLM-assisted resume screening and candidate matching
- Interview scheduling and email workflows
- Billing and multi-tenant data isolation

**Stack:** React · FastAPI · PostgreSQL · Redis · Docker · Stripe

[Case study](https://sajidmiya.com.np/work/nexhire) · [Live application](https://nexhire.sajidmiya.com.np)

### 5. [commit2connect-mcp](https://github.com/miyasajid19/commit2connect-mcp) — Developer workflow MCP

A Model Context Protocol integration connecting developer workflows with GitHub and LinkedIn capabilities.

- Repository and pull-request workflows
- Publishing workflows and long-running tasks
- Media and content operations through a unified tool interface

**Stack:** Python · FastMCP · OAuth 2.0 · GitHub API · LinkedIn API

### 6. [Portfolio Agent](https://github.com/miyasajid19/Portfolio-Agent) — Local-first assistant

A privacy-focused multimodal assistant designed around local inference and user-controlled workflows.

- Ollama-powered local inference and streaming chat
- Vision, tool calling, and persistent local memory
- Human approval checkpoints for controlled execution

**Stack:** Python · FastAPI · LangGraph · Ollama · SQLite

## Research

### HiPPA — Hierarchical Multi-Granularity Pronunciation Assessment

HiPPA explores pronunciation assessment at phoneme, word, and sentence levels. The approach uses reference-conditioned speech representations and a hierarchical multi-task learning setup, evaluated on the **SpeechOcean762** benchmark.

| Sentence-level metric | Pearson correlation |
|---|---:|
| Fluency | **0.754** |
| Prosody | **0.737** |
| Total score | **0.697** |

**Methodology:** WavLM · hierarchical multi-task learning · cross-attention · CTC-derived confidence features · score calibration

[Read the HiPPA paper (PDF)](https://ik.imagekit.io/miyasajid19/HiPPA.pdf)

## Technical toolkit

**Languages**

![Languages](https://skillicons.dev/icons?i=python,cpp,c,js,ts,sql)

**AI, ML & orchestration**

![AI and ML](https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn)

![LangChain](https://img.shields.io/badge/LangChain--1C3C3C?style=for-the-badge&logo=langchain&logoColor=white)  ![LangGraph](https://img.shields.io/badge/LangGraph--1C3C3C?style=for-the-badge&logo=langgraph&logoColor=white)  ![Deep Agents](https://img.shields.io/badge/Deep_Agents--245B8F?style=for-the-badge&logo=langchain&logoColor=white)  ![Ollama](https://img.shields.io/badge/Ollama--000000?style=for-the-badge&logo=ollama&logoColor=white)  ![FastMCP](https://img.shields.io/badge/FastMCP--3776AB?style=for-the-badge&logo=python&logoColor=white)  ![Tool Calling](https://img.shields.io/badge/Tool_Calling--412991?style=for-the-badge&logo=openai&logoColor=white)  ![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering--412991?style=for-the-badge&logo=openai&logoColor=white)

**Backend, data & infrastructure**

![Backend tools](https://skillicons.dev/icons?i=fastapi,flask,postgres,redis,mongodb,docker,aws,git,linux)

![Qdrant](https://img.shields.io/badge/Qdrant--DC244C?style=for-the-badge&logo=qdrant&logoColor=white)  ![FAISS](https://img.shields.io/badge/FAISS--00599C?style=for-the-badge&logo=python&logoColor=white)  ![ChromaDB](https://img.shields.io/badge/ChromaDB--F05A28?style=for-the-badge&logo=chroma&logoColor=white)  ![REST APIs](https://img.shields.io/badge/REST_APIs--009688?style=for-the-badge&logo=fastapi&logoColor=white)  ![Ragas](https://img.shields.io/badge/Ragas--3776AB?style=for-the-badge&logo=python&logoColor=white)  ![DeepEval](https://img.shields.io/badge/DeepEval--3776AB?style=for-the-badge&logo=python&logoColor=white)

**Frontend**

![Frontend tools](https://skillicons.dev/icons?i=react,nextjs,tailwind,html,css)
## GitHub

<div align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=miyasajid19&show_icons=true&hide_border=true&rank_icon=github&theme=transparent" alt="GitHub statistics" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=miyasajid19&layout=compact&hide_border=true&theme=transparent" alt="Most used languages" />
  <br />
  <img src="https://streak-stats.demolab.com?user=miyasajid19&hide_border=true&theme=transparent" alt="GitHub contribution streak" />
</div>

## Let's connect

I'm always interested in thoughtful conversations about applied AI, agent architecture, retrieval systems, evaluation, and speech technology.

- 🌐 **Portfolio:** [sajidmiya.com.np](https://sajidmiya.com.np)
- 💼 **LinkedIn:** [linkedin.com/in/sajidmiya](https://www.linkedin.com/in/sajidmiya/)
- ✉️ **Email:** [miyasajid19@gmail.com](mailto:miyasajid19@gmail.com)
- 🧑‍💻 **GitHub:** [@miyasajid19](https://github.com/miyasajid19)

<div align="center">

*Curious by default. Building, measuring, and improving — one system at a time.*

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:102a43,55:0e7490,100:14b8a6&height=100&section=footer" alt="" width="100%" />

</div>
