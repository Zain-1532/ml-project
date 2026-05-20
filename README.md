# Multi-Capability Agentic AI Assistant

A versatile, multi-modal command-line AI workspace built using the OpenAI API (`gpt-3.5-turbo`) featuring a robust local tool-execution engine, persistent conversational memory, and specialized text-processing pipelines.

---

## 🤖 What This Assistant Does
This assistant goes beyond simple static text generation—it is **agentic**. It has access to a collection of structured python functions. When a user submits a query involving mathematical operations, meteorological lookups, numerical data analysis, or industry definitions, the core orchestrator automatically recognizes the problem context, pauses text generation, calls the local Python logic, inspects the payload, and outputs a complete response.

---

## ⚙️ Installation & Environment Setup

Follow these setup steps to execute the terminal workspace locally:

### 1. Verify Project Directory Layout
Ensure all required core documentation and source elements are aligned inside your working environment:
```text
my-ai-assistant/
├── assistant.py
├── README.md
├── requirements.txt
└── .env.example