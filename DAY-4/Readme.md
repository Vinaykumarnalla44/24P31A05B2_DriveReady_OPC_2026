# Day 4 — Tool Calling (`@tool`), Pydantic Validation & Google Sheets Order Logging

An agentic ordering assistant for **ChronoCraft Watch Studio** powered by LangChain agents, custom Python tools, Pydantic schema validation, and live Google Sheets persistence[cite: 23].

## Features
- **LangChain Tool-Calling Agent:** Uses `create_agent` with `ChatGroq` (`openai/gpt-oss-20b`) to dynamically invoke tools rather than guessing prices or store hours[cite: 23].
- **Custom Tools (`@tool`):**
  - `get_price(item, qty)`: Calculates exact totals from the watch catalog[cite: 23].
  - `is_open(day)`: Checks daily studio opening hours[cite: 23].
  - `log_order(...)`: Validates and records confirmed customer orders[cite: 23].
- **Pydantic Data Validation:** Enforces strict typing and catalog item constraints via the `WatchOrder(BaseModel)` schema before saving orders[cite: 23].
- **Google Sheets Integration:** Authenticates via Google Colab and appends validated orders (`name`, `item`, `qty`, `date`, `gift_wrap`, `total`) directly to a live `ChronoCraft Watch Orders` spreadsheet using `gspread`[cite: 23].

## Prerequisites & Setup
1. Open the notebook in **Google Colab**[cite: 23].
2. Add `GROQ_API_KEY` to Colab Secrets[cite: 23].
3. Install dependencies:
   ```bash
   pip install -q langchain langchain-groq gspread
   ```[cite: 23]

## Usage
1. Run the first cell and complete the Google authentication prompt to create the `ChronoCraft Watch Orders` Google Sheet[cite: 23]. *(Note: On subsequent runs, switch `gc.create(...)` to `gc.open("ChronoCraft Watch Orders")`[cite: 23].)*
2. Execute the tool definitions and agent initialization cells[cite: 23].
3. Interact with `chat()` to check store timings, query prices, and log confirmed orders to your Google Sheet[cite: 23].