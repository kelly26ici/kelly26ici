<div align="center">

<!-- Hero Banner -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=0:0d1117,50:111827,100:0f172a&height=200&section=header&text=Rexkelly%20Muhoro%20Njoroge&fontSize=38&fontColor=38bdf8&fontAlignY=36&desc=AI%20%26%20ML%20Engineer%20%C2%B7%20Nairobi%2C%20Kenya&descSize=18&descAlignY=62&descAlign=50" width="100%" alt="Rexkelly Muhoro Njoroge Header" />

<!-- Dynamic Typing Subhead -->
<a href="https://github.com/kelly26ici">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=19&pause=1200&color=38BDF8&center=true&vCenter=true&width=660&lines=I+build+Python+services+that+use+LLMs%2C+agents%2C+and+RAG;Coding+is+my+hobby+too;FastAPI+%C2%B7+PostgreSQL+%C2%B7+Redis+%C2%B7+Qdrant+%C2%B7+Docker;Based+in+Nairobi%2C+Kenya" alt="Technical Focus" />
</a>

<p align="center">
  <a href="https://github.com/kelly26ici"><img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" /></a>
  <a href="https://wa.me/254794582488"><img src="https://img.shields.io/badge/WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp" /></a>
</p>

<!-- Technology Icon Strip -->
<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=py,pytorch,fastapi,postgres,redis,qdrant,supabase,vercel,cloudflare,docker,linux,arch,neovim,git,github,bash" alt="Tech Stack Icons" />
  </a>
</p>

</div>

---

### Hi, I'm Rex

I build AI systems — apps where language models do work with real data. Usually that means: a question comes in, the system looks up what it needs, a model turns that into an answer, and an API sends it to a person.

I live in Nairobi, Kenya, and I work mostly in Python.

I also code outside work hours. A lot of what I know came from building things nobody asked for — side projects, experiments, and time spent on whatever looked interesting. My terminal setup is nicer than it needs to be.

---

### What I work on

* **AI agents** — programs that decide what steps to take and call tools to get there: search a database, book an appointment, send a message. The tools are ordinary functions; the model picks the order.
* **RAG (retrieval-augmented generation)** — before answering, the system finds the documents that matter and hands them to the model, so the answer comes from the documents instead of a guess. Qdrant does the searching.
* **Memory** — saving conversation history and customer details (PostgreSQL, Redis) so the agent doesn't forget who it's talking to between messages.
* **Backend services** — FastAPI endpoints, webhooks, and Docker containers: they take in the customer's messages and keep the agent running.
* **ML models** — training and serving prediction models (scikit-learn, PyTorch), like the diabetes-risk API below.

---

### Samantha

> A WhatsApp assistant for a real-estate business.

When a customer messages the business, Samantha carries the conversation: it answers questions, searches the listing database for properties that fit the customer's budget and area, remembers what they asked about, and can book a viewing. The searches and bookings are tool calls — the same kind of query anyone would run against the listing data.

```text
customer message
      │
      ▼
FastAPI webhook ──► agent decides the next step
                       │          │           │
                       ▼          ▼           ▼
                  search      check       remember
                  listings    details    context
                  (Qdrant)   (Postgres)   (Redis)
                       │          │           │
                       └──────────┴───────────┘
                                  │
                                  ▼
                          reply to customer
```

**Stack**: `Python` · `FastAPI` · `PostgreSQL` · `Redis` · `Qdrant` · `LangGraph` · `WhatsApp Cloud API` · `Docker`

---

### Stack

#### AI / Machine Learning
<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Hugging_Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black" alt="Hugging Face" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white" alt="Scikit-Learn" />
  <img src="https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white" alt="OpenAI" />
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white" alt="NumPy" />
</p>

#### Agents
<p>
  <img src="https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=langchain&logoColor=white" alt="LangChain" />
  <img src="https://img.shields.io/badge/LangGraph-FF4F00?style=for-the-badge&logo=diagram-next&logoColor=white" alt="LangGraph" />
  <img src="https://img.shields.io/badge/MCP-7C3AED?style=for-the-badge&logo=anthropic&logoColor=white" alt="MCP" />
</p>

#### Platforms, Integrations & Infrastructure
<p>
  <img src="https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white" alt="Supabase" />
  <img src="https://img.shields.io/badge/Composio-171717?style=for-the-badge&logoColor=white" alt="Composio" />
  <img src="https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black" alt="Render" />
  <img src="https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white" alt="Vercel" />
  <img src="https://img.shields.io/badge/Cloudflare-F38020?style=for-the-badge&logo=cloudflare&logoColor=white" alt="Cloudflare" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge&logo=ollama&logoColor=white" alt="Ollama" />
</p>

---

### Projects

<table>
  <thead>
    <tr>
      <th>Project</th>
      <th>What it does</th>
      <th>Stack</th>
      <th>Stars / Forks</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong><a href="https://github.com/kelly26ici/Dreamhomesellers">LUXONN</a></strong> <sub>(dreamhomesellers)</sub></td>
      <td>Property marketplace for Kenya, built on Next.js and Supabase. Includes an AI assistant that answers questions about listings using the real listing data.</td>
      <td><code>Next.js</code> · <code>TypeScript</code> · <code>Supabase</code> · <code>AI Agent</code></td>
      <td>
        <img src="https://img.shields.io/github/stars/kelly26ici/Dreamhomesellers?style=flat-square&color=38bdf8" alt="LUXONN stars" />
        <img src="https://img.shields.io/github/forks/kelly26ici/Dreamhomesellers?style=flat-square&color=818cf8" alt="LUXONN forks" />
      </td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/kelly26ici/Simon">Simon</a></strong></td>
      <td>Personal AI assistant experiment — holds a conversation, keeps context across turns, runs small tasks.</td>
      <td><code>Python</code> · <code>LangChain</code> · <code>Voice/AI</code></td>
      <td>
        <img src="https://img.shields.io/github/stars/kelly26ici/Simon?style=flat-square&color=38bdf8" alt="Simon stars" />
        <img src="https://img.shields.io/github/forks/kelly26ici/Simon?style=flat-square&color=818cf8" alt="Simon forks" />
      </td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/kelly26ici/personal-pdf-chatbot">Business Chatbot</a></strong></td>
      <td>Answers customer questions from a company's own documents, with a FastAPI backend.</td>
      <td><code>Python</code> · <code>RAG</code> · <code>FastAPI</code></td>
      <td>
        <img src="https://img.shields.io/github/stars/kelly26ici/personal-pdf-chatbot?style=flat-square&color=38bdf8" alt="Business Chatbot stars" />
        <img src="https://img.shields.io/github/forks/kelly26ici/personal-pdf-chatbot?style=flat-square&color=818cf8" alt="Business Chatbot forks" />
      </td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/kelly26ici/diabetes-api">Diabetes API</a></strong></td>
      <td>Takes patient measurements and returns a diabetes-risk prediction from a trained scikit-learn model, served over HTTP and containerized.</td>
      <td><code>FastAPI</code> · <code>Scikit-Learn</code> · <code>Docker</code></td>
      <td>
        <img src="https://img.shields.io/github/stars/kelly26ici/diabetes-api?style=flat-square&color=38bdf8" alt="Diabetes API stars" />
        <img src="https://img.shields.io/github/forks/kelly26ici/diabetes-api?style=flat-square&color=818cf8" alt="Diabetes API forks" />
      </td>
    </tr>
    <tr>
      <td><strong><a href="https://github.com/kelly26ici/portfolio">Portfolio</a></strong></td>
      <td>My website — Next.js, some 3D visuals, and an assistant that answers questions about my work.</td>
      <td><code>Next.js</code> · <code>TypeScript</code> · <code>Three.js</code> · <code>Motion</code></td>
      <td>
        <img src="https://img.shields.io/github/stars/kelly26ici/portfolio?style=flat-square&color=38bdf8" alt="Portfolio stars" />
        <img src="https://img.shields.io/github/forks/kelly26ici/portfolio?style=flat-square&color=818cf8" alt="Portfolio forks" />
      </td>
    </tr>
  </tbody>
</table>

---

### How I like to work

A model is one part of the system. The parts around it — inputs, lookups, checks, logs — decide whether the thing actually works.

* One thing working end to end beats five half-built demos.
* Outside services rate-limit and return garbage sometimes. I add retries, fallbacks, and clear errors so one bad answer doesn't take the whole flow down.
* I try to check the whole flow with real inputs, not just the one example that happens to work.

Right now: agents that call real tools, RAG over actual documents, and whatever side project is annoying me this month.

---

### Certificates

#### <a href="https://catalog-education.oracle.com/pls/certview/sharebadge?id=4649197D449E80322331DC7AA017F074B16BB1676D57CBF5346EE53647F53B3E">Oracle Agentic AI Certified Foundations Associate</a>

<div align="center">

<a href="https://catalog-education.oracle.com/pls/certview/sharebadge?id=4649197D449E80322331DC7AA017F074B16BB1676D57CBF5346EE53647F53B3E">
  <img src="certs/oracle-agentic-ai-certified-foundations-associate.jpg" alt="Oracle Agentic AI Certified Foundations Associate certificate" width="520" />
</a>

**Rexkelly Muhoro Njoroge**  
Issued: January 1, 2027 · Valid through: January 1, 2029  
Credential ID: `334813042AAI26OFA`

[View Oracle certificate and verify credential](https://catalog-education.oracle.com/pls/certview/sharebadge?id=4649197D449E80322331DC7AA017F074B16BB1676D57CBF5346EE53647F53B3E) · [Oracle certification achievements](https://catalog-education.oracle.com/apex/r/certview/achievements/home?id=9633CADD68AFD23EB4CC921E83665285)

</div>

<!--
  To add another certificate: drop the image in certs/, copy one <td> block,
  and edit the file name, alt text, name, and issuer line. Two blocks per row.
-->

<table>
  <tr>
    <td align="center" colspan="2">
      <img src="certs/hugging-face-agents-course.webp" alt="Certificate of Excellence for completing the Hugging Face Agents Course" width="520" />
      <br/>
      <strong>Hugging Face Agents Course</strong>
      <br/>
      <sub>Certificate of Excellence · Hugging Face · Dec 2026</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
            <img src="certs/python.png" alt="Python Certification Course certificate" width="300" />
      <br/>
      <strong>Python</strong>
      <br/>
      <sub>Programming Hub · Jan 2026</sub>
    </td>
    <td align="center" width="50%">
            <img src="certs/python-3.png" alt="Python 3 Certification Course certificate" width="300" />
      <br/>
      <strong>Python 3</strong>
      <br/>
      <sub>Programming Hub · Nov 2025</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
            <img src="certs/python-advanced.png" alt="Python Advanced Certification Course certificate" width="300" />
      <br/>
      <strong>Python (Advanced)</strong>
      <br/>
      <sub>Programming Hub · Nov 2025</sub>
    </td>
    <td align="center" width="50%">
            <img src="certs/python-for-ai.png" alt="Python for A.I Certification Course certificate" width="300" />
      <br/>
      <strong>Python for AI</strong>
      <br/>
      <sub>Programming Hub · Jan 2026</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
            <img src="certs/machine-learning-using-python.png" alt="Machine learning using Python Certification Course certificate" width="300" />
      <br/>
      <strong>Machine Learning using Python</strong>
      <br/>
      <sub>Programming Hub · Jan 2026</sub>
    </td>
    <td align="center" width="50%">
            <img src="certs/machine-learning.png" alt="Machine Learning Certification Course certificate" width="300" />
      <br/>
      <strong>Machine Learning</strong>
      <br/>
      <sub>Programming Hub · Dec 2025</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
            <img src="certs/artificial-intelligence.png" alt="Artificial Intelligence Certification Course certificate" width="300" />
      <br/>
      <strong>Artificial Intelligence</strong>
      <br/>
      <sub>Programming Hub · Dec 2025</sub>
    </td>
    <td align="center" width="50%">
            <a href="https://freeacademy.ai/verify/FA-2026-AAPL-W94KA2"><img src="certs/agentic-ai-with-python.png" alt="Agentic AI with Python, LangChain and LangGraph certificate of completion" width="300" /></a>
      <br/>
      <strong>Agentic AI with Python</strong>
      <br/>
      <sub>LangChain and LangGraph · FreeAcademy.ai · Dec 2026</sub>
    </td>
  </tr>
  <tr>
    <td align="center" width="50%">
            <a href="https://cdn-uploads.huggingface.co/production/uploads/noauth/YjVS6Rl33NAi-f_JACPHL.webp"><img src="certs/hugging-face-agents-unit-1.webp" alt="Fundamentals of Agents, Hugging Face Agents Course certificate" width="300" /></a>
      <br/>
      <strong>Fundamentals of Agents</strong>
      <br/>
      <sub>Hugging Face · Unit 1 · Dec 2026</sub>
    </td>
    <td align="center" width="50%">
      <a href="certs/Rexkelly_Muhoro_Njoroge_CV_Final.pdf"><img src="https://img.shields.io/badge/Download_CV-PDF-e01f26?style=for-the-badge&logo=adobeacrobatreader&logoColor=white" alt="Download my CV" width="300" /></a>
      <br/>
      <strong>Curriculum Vitae</strong>
      <br/>
      <sub>PDF · 2 pages</sub>
    </td>
  </tr>
</table>
---

### Activity

<div align="center">

<!-- Generated via lowlighter/metrics automated workflow -->
<img src="./github-metrics.svg" width="100%" alt="Rexkelly's GitHub activity" />

</div>

---

<div align="center">
  <sub>Rexkelly Muhoro Njoroge · AI &amp; ML Engineer · <a href="https://github.com/kelly26ici">github.com/kelly26ici</a></sub>
</div>
