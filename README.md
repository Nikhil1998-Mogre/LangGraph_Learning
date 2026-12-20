# 🚀 LangGraph Learning – From Basics to Advanced Workflows

![Python](https://img.shields.io/badge/Python-3.10%2B-blue)
![LangGraph](https://img.shields.io/badge/LangGraph-Learning-green)
![AI](https://img.shields.io/badge/Focus-Agentic%20AI-purple)
![Status](https://img.shields.io/badge/Status-In%20Progress-orange)

Welcome to **LangGraph Learning!**

This repository documents my hands-on journey of learning **LangGraph**, a framework for building stateful, controllable, and multi-step AI agent applications using graph-based workflows.

The goal is to understand how LLM-powered applications work internally, starting from simple workflows and gradually progressing towards advanced agentic AI systems.

The concepts and implementations are based on hands-on practice, including learning resources from CampusX.

---

## 🎯 Learning Objectives

Through this repository, I aim to understand:

- Fundamentals of LangGraph and its architecture.
- Building LLM-powered workflows.
- Understanding Nodes, Edges, and State.
- Sequential and conditional execution.
- Parallel execution of multiple tasks.
- Iterative workflows and looping mechanisms.
- State management and persistence.
- Building intelligent and controllable AI agents.
- Understanding how LangGraph supports Agentic AI applications.

---

## 📚 Learning Roadmap

### 1. Getting Started with LangGraph

- Environment setup and installation.
- Understanding LangGraph fundamentals.
- Creating the first workflow.
- Understanding graph execution.

### 2. Basic Workflows

- Building a BMI workflow.
- Creating simple LLM workflows.
- Prompt chaining.
- Understanding sequential execution.

### 3. Advanced Workflow Patterns

| Workflow | Description |
|---|---|
| Conditional Workflow | Executes different paths based on conditions. |
| Iterative Workflow | Repeats operations until a condition is satisfied. |
| Parallel Workflow | Executes multiple independent tasks concurrently. |
| Persistence | Maintains workflow state across executions. |

### 4. Agentic AI Concepts

The long-term objective is to use these foundational concepts to build more advanced AI applications involving:

- Tool calling
- Multi-step reasoning
- Human-in-the-loop workflows
- Stateful AI agents
- Multi-agent systems

---

## 📂 Repository Structure

```text
LangGraph_Learning/
│
├── 0_test_installation.ipynb
├── 1_bmi_workflow.ipynb
├── 2_simple_llm_workflow.ipynb
├── 3_prompt_chaining.ipynb
│
├── conditional_workflow/
│
├── iterative_workflow/
│
├── parallel_workflow/
│
├── persistence/
│
└── README.md
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Primary programming language |
| LangGraph | Building graph-based AI workflows |
| LangChain | Working with LLM applications |
| Jupyter Notebook | Hands-on experimentation |
| LLMs | Language understanding and generation |
| Git & GitHub | Version control and documentation |

---

## ⚙️ Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Nikhil1998-Mogre/LangGraph_Learning.git
```

### 2. Navigate to the project

```bash
cd LangGraph_Learning
```

### 3. Create a virtual environment

```bash
python -m venv myenv
```

### 4. Activate the environment

**Windows:**

```powershell
myenv\Scripts\activate
```

**Linux / macOS:**

```bash
source myenv/bin/activate
```

### 5. Install dependencies

```bash
pip install langgraph langchain jupyter python-dotenv
```

Install any additional model-provider packages required by individual notebooks.

### 6. Start Jupyter Notebook

```bash
jupyter notebook
```

Open the notebooks and follow the learning sequence.

---

## 🧠 Why LangGraph?

Traditional LLM applications often follow a simple input → LLM → output pattern.

However, real-world AI applications require more control, including conditional decisions, loops, state management, tool execution, and multiple interacting agents.

LangGraph makes it possible to represent these operations as a graph.

**Core building blocks:**

- **State:** Stores information shared across workflow steps.
- **Nodes:** Perform individual operations.
- **Edges:** Define how execution moves between nodes.
- **Conditional Edges:** Decide the next execution path.
- **Persistence:** Save and restore workflow state.

---

## 🚧 Future Learning Goals

This repository will continue evolving as I explore more advanced concepts:

- [ ] LangGraph fundamentals
- [ ] Sequential and prompt-chaining workflows
- [ ] Conditional workflows
- [ ] Iterative workflows
- [ ] Parallel workflows
- [ ] State persistence and checkpointing
- [ ] Tool calling and function execution
- [ ] Human-in-the-loop
- [ ] ReAct agents
- [ ] Multi-agent architecture
- [ ] RAG using LangGraph
- [ ] End-to-end Agentic AI projects

---

## 📖 Learning Resources

- [LangGraph Official Documentation](https://docs.langchain.com/oss/python/langgraph/overview)
- [LangChain Documentation](https://docs.langchain.com/)
- [CampusX YouTube Channel](https://www.youtube.com/@campusx-official)

---

## 👨‍💻 About This Repository

This is my personal hands-on learning repository focused on understanding LangGraph and exploring how to build intelligent, stateful AI applications.

I believe in learning by building, experimenting, and documenting concepts along the way.

**Learning today. Building intelligent AI systems tomorrow!**

⭐ If you find this repository useful, feel free to explore and learn along with me.
