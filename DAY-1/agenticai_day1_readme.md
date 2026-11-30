# Agentic AI Workshop — Day 1: Groq LLM & Prompt Guard Setup

This notebook demonstrates how to initialize and query Large Language Models using `langchain_groq` and evaluate prompt injection risks using Meta's Llama Prompt Guard via the Groq SDK.

## Features
* **LangChain Groq Integration:** Configures `ChatGroq` using the `openai/gpt-oss-120b` model with deterministic output (`temperature=0`).
* **System Prompting & Constraints:** Implements a role-based customer support assistant (*Sweet Crumbs Home Bakery*) with strict factual guardrails and word-count formatting rules.
* **Prompt Injection Detection:** Uses `meta-llama/llama-prompt-guard-2-22m` via the native Groq client to score incoming user prompts for adversarial or unsafe instructions.

## Prerequisites
* Python 3.10+
* Google Colab (or local Jupyter environment)
* A valid **Groq API Key**

## Setup & Installation
1. Install the required package:
   ```bash
   pip install langchain_groq
   ```
2. Set your API key:
   * **In Google Colab:** Open the **Secrets** tab (key icon on the left sidebar) and add a new secret named `GROQ_API_KEY`.
   * **Locally:** Export it as an environment variable:
     ```bash
     export GROQ_API_KEY="your_api_key_here"
     ```

## Usage
1. **Run the initialization cells** to load `GROQ_API_KEY` and instantiate the `ChatGroq` client.
2. **Query the Bakery Assistant:** Use the `ask(question)` helper function to test constrained responses:
   ```python
   print(ask("What products do you offer?"))
   ```
3. **Test Prompt Guard:** Run the final cell to pass a sample jailbreak prompt to `meta-llama/llama-prompt-guard-2-22m` and inspect the returned risk probability score (`0.0` to `1.0`).