# Agentic AI Workshop — Day 2

This notebook covers foundational patterns for building conversational AI agents using Groq-hosted models, LangChain, and the OpenAI-compatible chat completions API.

## Contents & Tasks
1. **Environment & Safety Setup:**
   * Installs `langchain_groq` and configures `GROQ_API_KEY` via Colab Secrets.
   * Demonstrates prompt injection scoring with `meta-llama/llama-prompt-guard-2-22m`.
2. **Stateful Conversational Bot & Sliding-Window Memory (Task 1 & Task 4):**
   * Builds a multi-turn CLI chatbot for *Sweet Crumbs Home Bakery* using `openai/gpt-oss-20b`.
   * Implements sliding-window conversation history (`MAX_TURNS`) and demonstrates context retention vs. context truncation when `MAX_TURNS = 2`.
   * Includes API error handling (`RateLimitError`, `APIConnectionError`) and function call logging (`@log_call`).
3. **Few-Shot Intent Classification (Task 2):**
   * Uses `openai/gpt-oss-120b` with worked examples to classify incoming customer messages into `order`, `question`, or `complaint`.
4. **Structured JSON Extraction (Task 3):**
   * Extracts structured order details (`name`, `item`, `qty`, `date`, `eggless`) from natural language inputs and safely parses the response with `json.loads()`.
5. **Custom Business Assistant (Task 5):**
   * Adapts the conversational agent architecture for a new domain (*Fitness Studio*), complete with a custom package catalogue, pricing helper (`get_package_total`), and domain-specific system rules.

## Prerequisites
* Python 3.10+
* Google Colab (recommended) or Jupyter Notebook
* A **Groq API Key**

## Setup & Installation
1. Install dependencies:
   ```bash
   pip install langchain_groq openai
   ```
2. Configure your API key in Google Colab **Secrets** as `GROQ_API_KEY` (or set `os.environ["GROQ_API_KEY"]`).

## Running the Notebook
* Run cells sequentially from top to bottom.
* For interactive chat loops (Tasks 1, 4, and 5) and the JSON extractor (Task 3), type your message into the input prompt when executed. Type `bye`, `exit`, or `quit` to terminate a chat loop.