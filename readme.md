# 🧠 DRAFTER — LangGraph Agentic AI Writing Assistant

Drafter is an **agentic AI document editor** built with [LangGraph](https://github.com/langchain-ai/langgraph), [LangChain](https://www.langchain.com/), and [Groq](https://groq.com/).  
It demonstrates how **graph-based reasoning** and **tool-augmented AI** can work together to build a real interactive system — in this case, a writing assistant that can update and save documents autonomously.

---

## 🚀 Features

- **Interactive AI agent** that updates and saves text documents.  
- Built using **LangGraph**’s state management and **Groq’s fast Llama-3.1 models**.  
- Supports **tools** (`update`, `save`) that the AI can call autonomously.  
- Modular graph architecture — easy to extend with more tools (e.g. summarize, format, translate).  
- Runs entirely from your terminal — no external UI required.

---

## 🧩 How It Works

Drafter uses a **state graph** to coordinate the flow between:
1. **Agent node** — the reasoning LLM (using Groq + LangChain).
2. **Tool node** — executes concrete actions like updating or saving the document.

Each step updates the conversation’s **AgentState**, which stores message history.  
The agent decides when to continue editing or when to end after saving.

---

## 🏗️ Architecture Overview

```plaintext
┌────────────┐       ┌────────────┐
│   Agent    │  ---> │   Tools    │
│ (LLM +     │       │ (update,   │
│  reasoning)│ <---  │  save)     │
└────────────┘       └────────────┘
        │                   │
        └────> END when saved
