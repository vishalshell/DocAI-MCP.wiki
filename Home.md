
# DocAI-MCP Project Wiki

Welcome to the DocAI-MCP knowledge base!

---

## 1. What is Model Context Protocol (MCP)?

**MCP** is a modular software pattern for orchestrating AI/GenAI systems.  
- Each agent (Summarizer, Q&A, Translator, etc.) receives explicit “messages” (structured tasks) and returns structured responses.
- All agent interactions are logged and auditable.
- MCP enables you to chain, swap, or extend components without breaking the system.

**Benefits:**  
- Modular: add new agents without rewriting your app  
- Auditable: every action is traceable  
- Clear boundaries between responsibilities

---

## 2. What is Agent-to-Agent (A2A) Orchestration?

**A2A** means agents work together by passing messages, not by calling each other directly.
- The “orchestrator” receives a user’s request and routes it to the right agent(s) using MCP messages.
- Agents may call each other via the orchestrator, forming workflows (“chains”).
- You can compose, parallelize, or extend workflows easily.

**Example:**  
- User uploads a file → Orchestrator sends to Summarizer agent → Summary returned  
- User asks a question → Orchestrator sends to Q&A agent with doc context → Answer returned  
- User clicks “Translate” → Orchestrator sends summary to Translator agent → Translated summary returned

---

## 3. DocAI-MCP Technical Architecture

- **UI:** Gradio web interface (runs locally, browser-based)
- **Orchestrator:** Receives all UI/API requests and dispatches via MCP messages
- **Agents:**  
  - **Summarizer Agent:** Calls Ollama/Mistral to summarize document  
  - **Q&A Agent:** Calls Ollama/Mistral to answer questions with document context  
  - **Translator Agent:** Calls Ollama/Mistral to prompt-translate summary to chosen language

**Everything runs 100% local**. No file or query leaves your machine!

---

## 4. Security & Privacy

- **Zero Cloud API:** All LLM inference and logic runs on your hardware, via Ollama.
- **No telemetry, no tracking, no logging outside your system.**
- **Data never leaves your machine** (unless you choose to share).
- **Models can be swapped:** Use `llama2`, `mixtral`, or any open model supported by Ollama.

---

## 5. Limitations & Best Practices

- **Translation:** Prompt-based translation with Mistral/LLMs is “good enough” for casual/business use, but may be less accurate than Google Translate or other NMT APIs.  
- **Large Files:** Only the first ~3000 characters of a document are used for summarization or Q&A per request (for now—chunking or streaming can be added).
- **File Extraction:** Complex PDFs or DOCX files with images/tables may extract less text—try to upload clean, text-rich documents.
- **Performance:** Mistral runs much faster on a modern GPU; on CPU, responses are slower.

---

## 6. Glossary

- **LLM:** Large Language Model (e.g., Mistral, Llama2)
- **Agent:** Modular code unit for a specific task (e.g., Summarizer, Q&A)
- **Ollama:** Platform to run open LLMs locally ([ollama.com](https://ollama.com/))
- **Gradio:** Python UI framework for ML/web apps
- **MCP:** Model Context Protocol, for agent orchestration (message-passing)
- **A2A:** Agent-to-Agent orchestration, for modular workflows

---

## 7. Useful Links

- [Ollama Home](https://ollama.com/)
- [Ollama Installation](https://ollama.com/download)
- [Mistral Model Info](https://ollama.com/library/mistral)
- [Open LLM Leaderboard](https://huggingface.co/spaces/HuggingFaceH4/open_llm_leaderboard)
- [Gradio](https://gradio.app/)
- [MIT License](https://opensource.org/license/mit/)

---

## 8. Contributing

- Open issues or feature requests at [GitHub Issues](https://github.com/vishalshell/DocAI-MCP/issues)
- Pull requests welcome—add new agents, docs, UI enhancements, and more.
- For major changes, open a discussion first.

---

## 9. Contact

- Project lead: [Vishal](https://github.com/vishalshell)
- Business/enterprise integration: [Open an issue](https://github.com/vishalshell/DocAI-MCP/issues)

---

**Thank you for using DocAI-MCP! For the latest, see the [main repo](https://github.com/vishalshell/DocAI-MCP).**
