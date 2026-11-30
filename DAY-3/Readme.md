# Day 3 — LangChain LCEL Chain, Conversation History & Automated CSV Testing

An upgrade to the **ChronoCraft Watch Studio** assistant using LangChain Expression Language (LCEL), structured message history placeholders, and an automated CSV-based evaluation suite[cite: 22].

## Features
- **LangChain LCEL Pipeline:** Combines `ChatPromptTemplate`, `ChatGroq` (`openai/gpt-oss-120b`), and `StrOutputParser` into a clean `prompt | llm | StrOutputParser()` chain[cite: 22].
- **Conversation Memory:** Uses `MessagesPlaceholder("history")` to retain user context (such as customer names) across multiple turns[cite: 22].
- **Automated Regression Testing:** Generates `/content/watch_test.csv` with test prompts and expected keywords (`must_include`), then runs an automated pass/fail evaluation loop reporting overall accuracy[cite: 22].

## Prerequisites & Setup
1. Open the notebook in **Google Colab**[cite: 22].
2. Store your Groq API key in Colab Secrets as `GROQ_API_KEY`[cite: 22].
3. Install dependencies:
   ```bash
   pip install -q langchain langchain-groq
   ```[cite: 22]

## Usage
1. Execute the setup and chain cells to test multi-turn memory (`ask()` helper)[cite: 22].
2. Run the testing cell to generate `watch_test.csv` and execute `run_tests()` to verify prompt compliance and arithmetic accuracy[cite: 22].