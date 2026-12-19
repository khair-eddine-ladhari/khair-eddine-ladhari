<div align="center">

# Khair Eddine Ladhari

### Building intelligent systems that turn AI into real-world action.

**AI Developer · Agentic AI · LLMs & RAG · Computer Vision · Full-Stack Engineering**

Computer Science Student | Tunisia 🇹🇳

[![Portfolio](https://img.shields.io/badge/Portfolio-18181B?style=flat&logo=framer&logoColor=white)](https://khaireddineladhari.framer.website/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/khaireddine-ladhari-77505b302)
[![Email](https://img.shields.io/badge/Email-EA4335?style=flat&logo=gmail&logoColor=white)](mailto:khairdinldh@gmail.com)
[![Instagram](https://img.shields.io/badge/Instagram-E4405F?style=flat&logo=instagram&logoColor=white)](https://www.instagram.com/khaireddineldh/)

![Profile views](https://komarev.com/ghpvc/?username=khair-eddine-ladhari&style=flat&color=0969da&label=PROFILE+VIEWS)

</div>

---

## About Me

I'm a computer science student and AI developer focused on building reliable, practical AI-powered software. My interests span **agentic systems, LLM engineering, retrieval-augmented generation (RAG), computer vision, and full-stack development**.

I enjoy working across the entire engineering lifecycle: from designing intelligent workflows and data architectures to implementing APIs, integrating models, validating system behavior, and creating intuitive user experiences.

My goal is to build intelligent systems that do more than generate responses: they take meaningful actions, analyze visual information, verify outcomes, handle failures, and keep users in control. I value reproducible experiments, measurable performance, and well-tested engineering.

```python
class KhairEddineLadhari:
    def __init__(self):
        self.role = "AI Developer & Full-Stack Builder"
        self.location = "Tunisia"
        self.focus = [
            "Agentic AI & LLM Engineering",
            "Multi-Agent Systems & Tool Calling",
            "RAG & Vector Search",
            "Computer Vision & Industrial Visual Inspection",
            "Full-Stack & Backend Engineering",
            "SQL & Relational Databases",
        ]
        self.principles = [
            "Verify before declaring success",
            "Keep humans in control",
            "Build for reliability and usability",
            "Measure performance with reproducible evaluations",
        ]
```

## Professional Experience

### AI Agents & LLM Engineering Intern — Designet

**2026 · Two-month internship**

Internship in AI agents and LLM engineering, aligned with my interests in intelligent workflows and AI-powered software systems.

## Featured Engineering Projects

### [Computer Use AI Agent](https://github.com/khair-eddine-ladhari/computer_use-ai-agent) — Autonomous Desktop Automation

**Flagship project · Agentic AI · Reliability · Software Engineering**

A full-stack AI agent that translates natural-language requests into executable actions within a simulated Linux-style desktop. A structured execution pipeline connects LLM-based planning to frontend tools, backend authorization, deterministic verification, and bounded automatic recovery.

- Multi-step tool execution with structured desktop-state snapshots and action-result reporting.
- Evidence-driven verification of application, file, folder, and terminal actions; failed actions can trigger corrective replanning.
- Human-in-the-loop approval for terminal commands, per-task execution budgets, and duplicate-execution protection.
- JWT authentication, Argon2id password hashing, user-scoped resources, input validation, and API rate limiting.
- MongoDB-backed task tracking, conversation history, audit logs, and session restoration after refresh.
- Automated backend tests, Playwright browser tests, and GitHub Actions continuous integration.

`Next.js` `TypeScript` `React` `Express` `FastAPI` `CrewAI` `Gemini` `MongoDB` `Playwright` `GitHub Actions`

> The agent operates inside a controlled browser-based desktop simulation, not the host operating system or the real internet.

---

### [Industrial Defect Detection](https://github.com/khair-eddine-ladhari/industrial_defect_detection) — Automated Visual Quality Inspection

**Computer Vision · Industrial AI · Classical Image Processing**

A classical computer vision pipeline that automatically classifies industrial surface images, segments potential defects, and localizes them with bounding boxes, without neural networks or pretrained models.

- Bilateral filtering and multi-scale Black Top-Hat feature extraction for dark surface defects.
- Connected-component analysis, area and shape filtering, and selective cross-scale confirmation to reduce false alarms.
- Morphological closing and constrained seeded region growing to refine defect masks.
- Systematic grid search, error analysis, and reproducible evaluation with component-disjoint development and test splits.
- Five passing automated tests covering candidate rules, classification, mask growth, evaluation metrics, and dataset splitting.

| Evaluation metric | V1.1 |
| :--- | ---: |
| Accuracy | **95.83%** |
| Precision | 85.71% |
| Recall | 80.00% |
| F1-score | **82.76%** |
| Mean mask IoU | 36.16% |
| Average processing time | 1.164 s/image |

Evaluated on 120 Kolektor Surface-Defect Dataset (KSDD) images, reserved from parameter tuning and reused for version comparison. Processing time is specific to the measured environment.

`Python` `NumPy` `scikit-image` `Matplotlib` `unittest`

---

### [AgentDesk](https://github.com/khair-eddine-ladhari/agentdesk) — Multi-Agent AI Workspace

A full-stack workspace assistant with a six-agent LangGraph router for chat, RAG, structured information extraction, actions, summarization, and shopping. Human approval is required before consequential actions such as sending emails or creating tasks and meetings. A CrewAI shopping agent searches and compares product listings across multiple marketplaces via SerpApi.

`Next.js` `Express` `FastAPI` `LangGraph` `CrewAI` `Groq` `Pinecone` `MongoDB`

---

### [Product Detection](https://github.com/khair-eddine-ladhari/product_detection) — Multimodal AI & Content Moderation

An e-commerce moderation pipeline that compares listing descriptions with product images to identify misleading listings and potentially restricted or counterfeit products. The multimodal agent provides observations, while deterministic application logic decides the moderation outcome, separating model inference from consequential decisions.

`Python` `FastAPI` `CrewAI` `Gemini` `Pillow` `Express` `MongoDB`

---

### [MediCare AI](https://github.com/khair-eddine-ladhari/hospital-agent-project) — Healthcare AI & Clinical NLP

A multi-agent hospital-management assistant featuring RAG-powered clinical note retrieval, clinical note structuring with ICD-10 lookup, and patient-facing AI chat. The project explores how LLMs can support structured information workflows in healthcare.

`React` `TypeScript` `Node.js` `Groq` `LLaMA` `RAG`

---

### [DocChat / Learning AI Assistant](https://github.com/khair-eddine-ladhari/learning-ai-assistant) — Document Intelligence & RAG

A NotebookLM-inspired full-stack learning platform that turns uploaded PDFs into searchable study resources. Users can ask document-grounded questions, generate multiple-choice quizzes, and manage personal notes. The system combines JWT authentication and role-based access with a dedicated Python RAG microservice. Its repository documents deployment on Render.

`React` `Vite` `Tailwind CSS` `Express` `MongoDB` `FastAPI` `Pinecone` `Groq` `JWT` `Render`

---

### [Financial Agent](https://github.com/khair-eddine-ladhari/financial_agent) — Autonomous Research & Tool Calling

An AI financial research assistant that selects tools for retrieving stock data, searching the web, querying financial filings through RAG, and performing calculations. The project demonstrates dynamic tool selection and integration of external information sources.

`Python` `LangChain` `RAG` `Tool Calling`

<details>
<summary><strong>Additional project — Product Feedback Intelligence</strong></summary>

### [Product Feedback Intelligence](https://github.com/khair-eddine-ladhari/product-feedback-intelligence) — AI-Powered Customer Insights

A RAG application for exploring 5,317 Uber user reviews from December 2024, combining conversational retrieval and an administrative insights dashboard to support customer-feedback analysis.

`Python` `Streamlit` `ChromaDB` `Groq` `RAG`

</details>

## Technical Skills

### Agentic AI, LLMs & Retrieval Systems

![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat&logo=openai&logoColor=white)
![Groq](https://img.shields.io/badge/Groq-F54703?style=flat&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?style=flat&logo=googlegemini&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat&logo=langchain&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat&logo=langgraph&logoColor=white)
![CrewAI](https://img.shields.io/badge/CrewAI-FF6F00?style=flat&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-FFD21E?style=flat&logo=huggingface&logoColor=black)
![RAG](https://img.shields.io/badge/RAG-00897B?style=flat&logoColor=white)
![Tool Calling](https://img.shields.io/badge/Tool_Calling-0081CB?style=flat&logoColor=white)

### Computer Vision & Image Processing

![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![scikit-image](https://img.shields.io/badge/scikit--image-F7931E?style=flat&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat&logoColor=white)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-2563EB?style=flat&logoColor=white)
![Image Segmentation](https://img.shields.io/badge/Image_Segmentation-0F766E?style=flat&logoColor=white)

Classical image processing, denoising, contrast enhancement, adaptive thresholding, morphological operations, edge detection, multi-scale feature extraction, connected-component analysis, segmentation, defect localization, hyperparameter optimization, and performance evaluation (precision, recall, F1-score, and IoU).

### Programming Languages & Data

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-334155?style=flat&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)

### Databases & Storage

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat&logo=mongodb&logoColor=white)
![Pinecone](https://img.shields.io/badge/Pinecone-18181B?style=flat&logoColor=white)
![ChromaDB](https://img.shields.io/badge/ChromaDB-4A154B?style=flat&logoColor=white)

Relational modeling, SQL queries, joins, aggregation, subqueries, views, indexing fundamentals, and vector retrieval.

### Full-Stack & Backend Engineering

![React](https://img.shields.io/badge/React-61DAFB?style=flat&logo=react&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat&logo=nextdotjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=flat&logo=express&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat&logo=fastapi&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat&logo=tailwindcss&logoColor=white)

### Software Quality, Security & CI

![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?style=flat&logoColor=white)
![unittest](https://img.shields.io/badge/Unit_Testing-3776AB?style=flat&logo=python&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=flat&logo=jsonwebtokens&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3E67B1?style=flat&logo=zod&logoColor=white)
![Render](https://img.shields.io/badge/Render-000000?style=flat&logo=render&logoColor=white)

Automated testing, API validation, authentication and authorization, action verification, and continuous integration.

### Design & User Experience

![Figma](https://img.shields.io/badge/Figma-F24E1E?style=flat&logo=figma&logoColor=white)
![Framer](https://img.shields.io/badge/Framer-0055FF?style=flat&logo=framer&logoColor=white)
![Adobe Photoshop](https://img.shields.io/badge/Adobe_Photoshop-31A8FF?style=flat&logo=adobephotoshop&logoColor=white)
![Adobe Premiere Pro](https://img.shields.io/badge/Adobe_Premiere_Pro-9999FF?style=flat&logo=adobepremierepro&logoColor=white)
![UI/UX Design](https://img.shields.io/badge/UI%2FUX_Design-9C27B0?style=flat&logoColor=white)

## Certifications & Coursework

| Certificate / Learning Program | Provider |
| :--- | :--- |
| Getting Started with Deep Learning | NVIDIA Deep Learning Institute (DLI) |
| [Image Processing in Python](https://app.datacamp.com/learn/courses/image-processing-in-python) | DataCamp |
| Associate AI Engineer for Developers | DataCamp |
| [Developing LLM Applications with LangChain](https://app.datacamp.com/learn/courses/developing-llm-applications-with-langchain) | DataCamp |
| Developing AI Systems with the OpenAI API | DataCamp |
| Vector Databases for Embeddings with Pinecone | DataCamp |
| Introduction to Embeddings with the OpenAI API | DataCamp |
| LLMOps Concepts | DataCamp |
| Working with Hugging Face | DataCamp |
| Prompt Engineering with the OpenAI API | DataCamp |
| Working with the OpenAI API | DataCamp |
| Google UX Design Professional Certificate | Coursera |

<div align="center">

### Intelligent by design. Reliable by engineering.

Open to AI engineering internships, technical collaborations, and opportunities to build meaningful software.

[Portfolio](https://khaireddineladhari.framer.website/) · [LinkedIn](https://www.linkedin.com/in/khaireddine-ladhari-77505b302) · [Email](mailto:khairdinldh@gmail.com)

</div>
