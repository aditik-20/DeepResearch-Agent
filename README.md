# 🧠 ResearchMind AI
### An Agentic Multi-Agent Research Paper Intelligence System

> **Under the mentorship of Aryeesh Sir**  
> **Coding Blocks School of Technology**

---

## 📖 Overview

ResearchMind AI is an advanced **Agentic AI-powered Research Paper Intelligence System** designed to help researchers, students, and developers efficiently discover, analyze, compare, and synthesize machine learning research papers.

Unlike traditional search systems that rely on keyword matching, ResearchMind AI combines **semantic search**, **Large Language Models (LLMs)**, **LangGraph**, and **multi-agent orchestration** to autonomously retrieve relevant research papers, extract evidence, compare methodologies, identify research gaps, and generate comprehensive research summaries with citations.

The project demonstrates how modern Agentic AI systems can automate complex literature review workflows through collaborative AI agents.

---

# 🚀 Features

### 🔍 Semantic Paper Search
- Natural language search
- FAISS vector database
- SentenceTransformer embeddings
- High-speed similarity retrieval

---

### 📄 Automatic Paper Summarization
- Facebook BART Large CNN
- Concise summaries
- Research-focused outputs

---

### 🔑 Keyword Extraction
- KeyBERT
- Automatic keyphrase extraction
- Topic identification

---

### 🧠 Hybrid Research Intelligence
- Named Entity Recognition (NER)
- Research paper comparison
- Semantic understanding
- Literature analysis

---

### 🤖 LangChain Tool Calling
Custom AI tools including:

- Paper Search
- Paper Summarization
- Keyword Extraction
- Paper Comparison

---

# ⚡ Agentic AI Architecture

The project evolves beyond a traditional RAG pipeline into a **LangGraph-based Multi-Agent AI System**.

## Version 1 Agents

- 🧠 Memory Agent
- 📋 Planner Agent
- 🔍 Search Agent
- 📑 Evidence Agent
- ✅ Critic Agent
- ✍️ Writer Agent
- 🔄 Reflection Agent
- 📚 Citation Agent

---

## Version 2 Advanced Supervisor Architecture

The advanced workflow introduces dynamic routing through a Supervisor Agent.

### 🤖 Supervisor Agent
Controls execution flow dynamically based on the current system state.

### 📋 Planner Agent
Creates structured execution plans using prioritized JSON tasks.

### 🔍 Search Agent
Retrieves research papers using the existing FAISS semantic search engine.

### 📑 Evidence Agent
Extracts key findings from retrieved papers.

### 📊 Compare Agent
Generates structured comparison tables including:

- Objective
- Methodology
- Dataset
- Advantages
- Limitations
- Applications

### 🔬 Research Gap Agent
Identifies

- Open problems
- Future work
- Conflicting findings
- Unexplored research areas

### ✅ Critic Agent
Evaluates evidence quality using:

- Confidence Score
- Evidence Quality
- Missing Information
- Recommendation

### ✍️ Writer Agent
Synthesizes a comprehensive research report.

### 🔄 Reflection Agent
Self-evaluates and improves generated responses.

### 📚 Citation Agent
Generates references in:

- APA
- IEEE
- BibTeX

---

# 🏗️ Architecture

```text
                    Supervisor Agent
                           │
        ┌──────────────────┼──────────────────┐
        │                  │                  │
        ▼                  ▼                  ▼
   Planner Agent      Memory Manager    Previous Context
        │
        ▼
 Structured Task Plan
        │
        ▼
   Semantic Search (FAISS)
        │
        ▼
  Evidence Extraction
        │
        ▼
   Paper Comparison
        │
        ▼
 Research Gap Analysis
        │
        ▼
    Critic Evaluation
        │
   ┌────┴───────────┐
   │                │
Search Again     Writer Agent
                     │
                     ▼
              Reflection Agent
                     │
                     ▼
              Citation Agent
                     │
                     ▼
               Final Report
```

---

# 🛠️ Technology Stack

## Programming

- Python

## Machine Learning

- Sentence Transformers
- Hugging Face Transformers
- Facebook BART
- KeyBERT

## Vector Search

- FAISS

## LLM

- Groq API
- Llama 3.1 8B Instant

## Agent Framework

- LangChain
- LangGraph

## NLP

- Hugging Face Pipelines
- Named Entity Recognition

## Data

- HuggingFace Datasets
- ML ArXiv Papers Dataset

---

# 📂 Project Workflow

```
User Query
      │
      ▼
Planner Agent
      │
      ▼
Semantic Search
      │
      ▼
Retrieve Relevant Papers
      │
      ▼
Summarization
      │
      ▼
Evidence Extraction
      │
      ▼
Paper Comparison
      │
      ▼
Research Gap Detection
      │
      ▼
Critic Evaluation
      │
      ▼
Writer Agent
      │
      ▼
Reflection Agent
      │
      ▼
Citation Generation
      │
      ▼
Final Research Report
```

---

# 📊 Dataset

**ML ArXiv Papers Dataset**

- Source: Hugging Face Datasets
- 15,000 Machine Learning Research Papers
- Titles
- Abstracts
- Semantic Embeddings

---

# 📈 Key Capabilities

✅ Semantic Search

✅ Research Paper Retrieval

✅ Automatic Summarization

✅ Keyword Extraction

✅ Paper Comparison

✅ Research Gap Detection

✅ Multi-Agent Collaboration

✅ Reflection-Based Answer Improvement

✅ Citation Generation

✅ Session Memory

✅ Dynamic Workflow Routing

---

# ⚡ Agentic AI Architecture

Unlike a traditional AI system that follows a fixed sequence of steps, ResearchMind AI uses an **Agentic AI architecture** where multiple specialized AI agents work together to solve a research problem. Each agent has a specific responsibility, communicates through a shared state, and contributes to producing a comprehensive final answer.

The workflow is powered by **LangGraph**, enabling agents to collaborate, make decisions, evaluate their own outputs, and dynamically determine the next action based on the current state of the research process.

---

## 🧠 Version 1 – Multi-Agent Workflow

The first version introduces a collaborative multi-agent pipeline where each agent performs a dedicated task.

### 🧠 Memory Agent
Stores previous user queries and retrieved papers during the current session. This allows the system to use earlier interactions as context for future requests.

### 📋 Planner Agent
Analyzes the user's research question and breaks it into smaller research tasks, making the overall workflow more organized.

### 🔍 Search Agent
Uses the FAISS semantic search engine to retrieve the most relevant research papers based on the user's natural language query instead of simple keyword matching.

### 📑 Evidence Agent
Reads the retrieved papers and extracts the most important findings, helping the system focus only on relevant information.

### ✅ Critic Agent
Reviews the collected evidence and determines whether enough information has been gathered. If the evidence is insufficient, it requests another search iteration.

### ✍️ Writer Agent
Combines all collected evidence into a clear and structured research response that directly answers the user's query.

### 🔄 Reflection Agent
Performs a final review of the generated response to improve clarity, readability, and overall quality before presenting it to the user.

### 📚 Citation Agent
Automatically generates formatted references for the retrieved research papers to support the generated answer.

---

# 🚀 Version 2 – Advanced Supervisor-Based Agentic AI

The second version upgrades the system into a **Supervisor-led Agentic AI architecture**. Instead of following a fixed workflow, a Supervisor Agent dynamically decides which agent should execute next based on the current progress of the research process.

This makes the system more flexible, intelligent, and closer to how autonomous AI assistants operate.

---

### 🤖 Supervisor Agent
Acts as the central coordinator of the entire workflow. It continuously monitors the system state and decides which specialized agent should execute next.

### 📋 Planner Agent
Generates a structured research plan in JSON format with prioritized tasks, providing a clear roadmap for solving the user's query.

### 🔍 Search Agent
Executes the research plan by retrieving the most relevant papers from the FAISS vector database using semantic similarity.

### 📑 Evidence Agent
Analyzes the retrieved papers and extracts the most relevant findings, technical details, and supporting information needed for answering the query.

### 📊 Compare Agent
Automatically compares multiple research papers and creates an easy-to-read comparison table covering objectives, methodology, datasets, advantages, limitations, and applications.

### 🔬 Research Gap Agent
Examines the retrieved literature to identify unresolved problems, future research opportunities, conflicting findings, and unexplored areas.

### ✅ Critic Agent
Evaluates the quality of the gathered evidence by assigning a confidence score and identifying missing information. If necessary, it requests another search cycle before continuing.

### ✍️ Writer Agent
Synthesizes all collected information into a comprehensive research report with a logical structure and easy-to-understand explanations.

### 🔄 Reflection Agent
Reviews the generated report, checks for completeness and clarity, and suggests improvements before the final response is produced.

### 📚 Citation Agent
Generates research references in multiple academic formats including **APA**, **IEEE**, and **BibTeX**, making the output suitable for academic use.

---

## 🌟 Why This is Agentic AI

ResearchMind AI demonstrates the key characteristics of an Agentic AI system:

- 🤖 Multiple specialized AI agents working together
- 🧠 Shared memory and contextual reasoning
- 📋 Autonomous task planning
- 🔄 Dynamic decision-making through a Supervisor Agent
- 📑 Evidence-based reasoning
- 🔍 Iterative information retrieval
- ✍️ Self-reflection and response improvement
- 📚 Automatic citation generation
- 📊 Research paper comparison
- 🔬 Research gap identification

Instead of relying on a single language model to answer every question, ResearchMind AI distributes responsibilities across multiple intelligent agents that collaborate to produce more accurate, explainable, and structured research insights.

# 📸 Example Query

```
Compare Vision Transformers and CNNs for medical image segmentation.
```

The system automatically:

- Plans the research strategy
- Searches relevant papers
- Extracts evidence
- Compares methodologies
- Identifies research gaps
- Evaluates evidence quality
- Generates a detailed report
- Produces APA, IEEE, and BibTeX citations

---

# 📌 Future Improvements

- Persistent long-term memory
- Web search integration
- PDF ingestion
- Citation verification
- Multi-modal research analysis
- Knowledge graph generation
- Research trend visualization
- Interactive web interface

---

# 🎯 Learning Outcomes

This project demonstrates practical implementation of:

- Retrieval-Augmented Generation (RAG)
- Semantic Search
- Vector Databases
- Agentic AI
- Multi-Agent Systems
- LangGraph Workflows
- LLM Tool Calling
- Autonomous Planning
- Research Intelligence Systems

---

# 👨‍💻 Acknowledgements

**Mentorship**

Aryeesh Sir

**Institution**

Coding Blocks School of Technology

---

# 📜 License

This project is intended for educational and research purposes.
