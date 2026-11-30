# Day 2 — OpenAI-Compatible API, Catalog Dictionary, JSON & Stateful Chat Loop

A foundational Python notebook demonstrating how to connect to the Groq API using the OpenAI-compatible client, manage product data with Python dictionaries and JSON, and build a stateful conversational assistant for **ChronoCraft Watch Studio**[cite: 21].

## Features
- **OpenAI-Compatible Groq Integration:** Connects to `https://api.groq.com/openai/v1` using `openai/gpt-oss-120b`[cite: 21].
- **Structured System Prompting:** Enforces strict role, facts, guardrails (no delivery promises, store manager fallback), and bilingual (English/Telugu) response formatting under 50 words[cite: 21].
- **Catalog & JSON Operations:** Demonstrates safe dictionary lookups (`.get()`), price calculation functions, and serialization/deserialization (`json.dumps` / `json.loads`)[cite: 21].
- **Stateful CLI Chat Loop:** Maintains a rolling conversation history (`MAX_TURNS = 8`) with `@functools.wraps` call logging and graceful handling of `RateLimitError` and `APIConnectionError`[cite: 21].

## Prerequisites & Setup
1. Open the notebook in **Google Colab**[cite: 21].
2. Add your Groq API key to Colab Secrets under the name `GROQ_API_KEY`[cite: 21].
3. Install dependencies:
   ```bash
   pip install -q openai
   ```[cite: 21]

## Usage
1. Run the cells sequentially to test basic completions, prompt rules, dictionary lookups, and JSON serialization[cite: 21].
2. Run the final cell to start the interactive terminal chat loop[cite: 21]. Type `bye`, `exit`, or `quit` to end the session[cite: 21].