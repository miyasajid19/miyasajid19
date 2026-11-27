<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:102a43,50:0e7490,100:14b8a6&height=220&section=header&text=Sajid%20Miya&fontSize=54&fontColor=ffffff&fontAlignY=38&desc=AI%20Engineer%20%7C%20Agentic%20Systems%20%7C%20Applied%20Research&descAlignY=60&fontAlign=50" alt="Sajid Miya — AI Engineer" />
</p>

<p align="center">
  <a href="https://sajidmiya.com.np"><img src="https://img.shields.io/badge/Portfolio-Visit-0f766e?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
  <a href="mailto:miyasajid19@gmail.com"><img src="https://img.shields.io/badge/Email-Contact-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
  <a href="https://www.linkedin.com/in/sajidmiya/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://github.com/miyasajid19"><img src="https://img.shields.io/badge/GitHub-Follow-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
</p>

<p align="center">
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=18&pause=1200&center=true&vCenter=true&width=850&lines=I+build+AI+systems+that+work+beyond+the+demo.;Agentic+workflows+%7C+RAG+%7C+LLM+evaluation;Reliable+backends+%7C+MCP+integrations+%7C+Local-first+AI;Research+in+speech+and+pronunciation+assessment" alt="Animated introduction" />
</p>

---

## About

I'm an **AI / LLM Engineer** focused on building practical, production-minded AI systems. My work spans agent orchestration, retrieval-augmented generation, backend architecture, evaluation, and privacy-conscious local AI.

- 🎓 **B.E. Computer Science**, Thapar Institute of Engineering & Technology (2023–2027)
- 🧠 **Core interests:** agentic systems, advanced RAG, tool-using agents, LLM evaluation, and multimodal AI
- 🔬 **Research:** HiPPA, a hierarchical pronunciation-assessment approach evaluated on SpeechOcean762
- 🛠️ **Engineering:** Python, FastAPI, LangGraph, PostgreSQL, vector search, and FastMCP
- 🌍 **Open to:** AI / LLM Engineer opportunities in India, Nepal, and remote teams

## What I work on

| Focus | Engineering interests |
|---|---|
| **Agentic systems** | Stateful workflows, multi-agent orchestration, tool calling, MCP |
| **Retrieval & knowledge** | Hybrid search, RAG, reranking, GraphRAG, retrieval evaluation |
| **LLM quality** | Groundedness, faithfulness, relevance, DeepEval, Ragas |
| **AI product engineering** | FastAPI services, multi-tenant systems, integrations, deployment |
| **Local-first AI** | Private inference, on-device workflows, user-controlled data |

## Selected projects

A selection of AI products, infrastructure, and developer tools I've built.

### SaviraCortex — Evidence-aware AI workspace
A full-stack AI platform combining conversational AI, document intelligence, and image generation. Its retrieval pipeline brings together dense vector search, BM25, result fusion, and reranking to provide relevant supporting context for generation.

**Highlights**
- Document ingestion and retrieval workflows with provenance-aware evidence
- Hybrid retrieval using Qdrant, embeddings, and BM25
- LangGraph-based orchestration and model-provider routing
- Dedicated API gateway, authentication, and organization workflows

**Stack:** Python · FastAPI · Next.js · LangGraph · Qdrant · PostgreSQL · Firebase

[Backend](https://github.com/miyasajid19/SaviraCortex-v0.1-Backend) · [Frontend](https://github.com/miyasajid19/SaviraCortex-v0.1-Frontend)

### SaviraNexus — Human-in-the-loop agent orchestration
An agent operations platform designed to connect autonomous workers with human operators through task coordination, messaging, and isolated development environments.

**Highlights**
- Human-in-the-loop task workflows and operator-assistance tickets
- Isolated development sandboxes and MCP-based tooling
- Redis-backed messaging, task updates, and file exchange
- Web and mobile interfaces for monitoring agent work

**Stack:** Python · FastAPI · Redis · MCP · Daytona · Next.js

### SaviraNous — Conversational AI tutor
A conversational learning application with document and web retrieval, persistent conversations, and layered memory.

**Highlights**
- PDF and web RAG with vector retrieval and cross-encoder reranking
- Persistent threads, checkpoint restoration, and conversation management
- Evaluated 38 curated cases: **0.990 answer relevancy**, **0.978 faithfulness**, and **0.925 contextual recall**
- Secure multi-user workflows and an administration interface

**Stack:** Python · FastAPI · PostgreSQL · Electron · FAISS · ChromaDB · DeepEval

[Application](https://synapselearn.sajidmiya.com.np) · [Backend](https://github.com/miyasajid19/SaviraNous) · [Frontend](https://github.com/miyasajid19/SaviraNous-frontend)

### NexHire — AI-native hiring platform
An end-to-end recruitment product supporting candidate screening, matching, interview coordination, and hiring workflows.

**Highlights:** LLM-assisted resume screening · candidate matching · scheduling · email workflows · billing and multi-tenant data isolation

**Stack:** React · FastAPI · PostgreSQL · Redis · Docker · Stripe

[Product case study](https://sajidmiya.com.np/work/nexhire) · [Live application](https://nexhire.sajidmiya.com.np)

### commit2connect-mcp — Developer workflow MCP
A FastMCP integration connecting developer workflows with GitHub and LinkedIn capabilities through a unified tool interface.

**Highlights:** repository operations · pull-request workflows · publishing workflows · long-running tasks · media uploads

**Stack:** Python · FastMCP · OAuth 2.0 · GitHub REST API · LinkedIn API

### Portfolio Agent — Local-first assistant
A privacy-focused multimodal assistant built around local inference and user-controlled workflows.

**Highlights:** Ollama inference · streaming chat · vision and tool calling · persistent local memory · human approval checkpoints

**Stack:** Python · FastAPI · LangGraph · Ollama · SQLite

## Research

### HiPPA — Hierarchical Multi-Granularity Pronunciation Assessment

A reference-conditioned pronunciation-assessment pipeline built around WavLM and the SpeechOcean762 benchmark. The approach extends assessment from phoneme-level scoring to word- and sentence-level metrics.

| Metric | Pearson correlation |
|---|---:|
| Sentence fluency | **0.754** |
| Sentence prosody | **0.737** |
| Sentence total | **0.697** |

**Methodology:** hierarchical multi-task transformer · cross-attention · CTC-derived confidence features · score calibration

[Read the HiPPA paper (PDF)](https://ik.imagekit.io/miyasajid19/HiPPA.pdf)

## Technical toolkit

<p>
  <strong>Languages</strong><br />
  <img src="https://skillicons.dev/icons?i=python,cpp,c,js,ts,sql" alt="Python, C++, C, JavaScript, TypeScript, SQL" />
</p>
<p>
  <strong>AI, ML & orchestration</strong><br />
  <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,sklearn" alt="PyTorch, TensorFlow, scikit-learn" /><br />
  LangChain · LangGraph · Deep Agents · Ollama · FastMCP · Tool Calling · Prompt Engineering
</p>
<p>
  <strong>Backend, data & infrastructure</strong><br />
  <img src="https://skillicons.dev/icons?i=fastapi,flask,postgres,redis,mongodb,docker,aws,git,linux" alt="FastAPI, Flask, PostgreSQL, Redis, MongoDB, Docker, AWS, Git, Linux" /><br />
  Qdrant · FAISS · ChromaDB · REST APIs · Ragas · DeepEval
</p>
<p>
  <strong>Frontend</strong><br />
  <img src="https://skillicons.dev/icons?i=react,nextjs,tailwind,html,css" alt="React, Next.js, Tailwind CSS, HTML, CSS" />
</p>

## GitHub activity

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=miyasajid19&show_icons=true&hide_border=true&rank_icon=github&theme=transparent" alt="GitHub statistics" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=miyasajid19&layout=compact&hide_border=true&theme=transparent" alt="Most used languages" />
</p>
<p align="center">
  <img src="https://streak-stats.demolab.com?user=miyasajid19&hide_border=true&theme=transparent" alt="GitHub contribution streak" />
</p>

## Connect

- 🌐 **Portfolio:** [sajidmiya.com.np](https://sajidmiya.com.np)
- 💼 **LinkedIn:** [linkedin.com/in/sajidmiya](https://www.linkedin.com/in/sajidmiya/)
- ✉️ **Email:** [miyasajid19@gmail.com](mailto:miyasajid19@gmail.com)

<p align="center"><em>Curious by default. Building, measuring, and improving—one system at a time.</em></p>
<p align="center"><img src="https://capsule-render.vercel.app/api?type=waving&color=0:102a43,50:0e7490,100:14b8a6&height=100&section=footer" alt="" /></p>
