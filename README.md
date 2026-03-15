# My First Chatbot 🤖

A conversational AI chatbot built with Streamlit that can answer general questions **and** answer questions about your own PDF documents using RAG (Retrieval-Augmented Generation).

---

## What Does It Do?

- **General chat** — Ask it anything (like ChatGPT) and it responds using an AI model via OpenRouter.
- **PDF Q&A** — Upload any PDF (e.g. a brochure, research paper, manual) and ask questions specifically about that document. The bot finds the most relevant parts and answers based on the content.

---

## How It Works (Simple Explanation)

```
You ask a question
       ↓
[No PDF uploaded]          [PDF uploaded]
       ↓                         ↓
  Ask LLM directly         Extract text from PDF
       ↓                         ↓
   Get answer              Split into small chunks
                                 ↓
                         Convert chunks to embeddings
                         (numeric meaning of text)
                                 ↓
                         Store in FAISS vector database
                                 ↓
                         Find chunks most similar to your question
                                 ↓
                         Send those chunks + question to LLM
                                 ↓
                           Get answer
```

---

## Tech Stack

| Technology | Purpose |
|---|---|
| **Streamlit** | Web UI framework — builds the browser interface |
| **pdfplumber** | Extracts text from uploaded PDF files |
| **LangChain** | Orchestration framework — connects all components together |
| **OpenAI Embeddings** | Converts text into numbers (vectors) so similarity can be measured |
| **FAISS** | Vector database — stores and searches embeddings efficiently |
| **ChatOpenAI (LLM)** | The AI model that generates the final answer |
| **OpenRouter** | API gateway — provides access to AI models (like GPT-4o-mini) |

---

## Key Concepts

### RAG (Retrieval-Augmented Generation)
Instead of asking the AI to "remember" everything in a document, RAG:
1. **Retrieves** relevant pieces of the document based on your question
2. **Augments** the prompt with that context
3. **Generates** an answer using only that context

This makes answers accurate and grounded in the actual document.

### Embeddings
Text is converted into a list of numbers (a vector) that captures its meaning. Similar sentences have similar vectors. This is how the app finds the most relevant parts of your PDF for any given question.

### FAISS
A library by Meta that stores vectors and lets you search for the most similar ones very quickly — even across thousands of chunks.

### MMR (Maximal Marginal Relevance)
The retriever uses MMR to fetch results that are both relevant **and** diverse — so you don't get 4 nearly identical chunks, but rather 4 different relevant sections.

---

## Project Structure

```
genbot/
├── chatbot.py        # Main application code
├── requirements.txt  # Python dependencies
├── .env              # Your API key (NOT pushed to GitHub)
├── .gitignore        # Files excluded from Git
├── README.md         # This file
└── .venv/            # Python virtual environment (dependencies)
```

---

## How to Run

1. Clone the repository:
   ```bash
        git clone <your-repo-url>
        cd genbot
   ```

2. Create a virtual environment and install dependencies:
        ```bash
        python3 -m venv .venv
        source .venv/bin/activate
        pip install -r requirements.txt
        ```

3. Create a `.env` file and add your OpenRouter API key:
        ```
        OPENROUTER_API_KEY=your_key_here
        ```
        Get a free key at [openrouter.ai](https://openrouter.ai)

4. Run the app:
        ```bash
        .venv/bin/python -m streamlit run chatbot.py
        ```

5. Open your browser at: `http://127.0.0.1:8501`

6. Ask a general question, or upload a PDF from the sidebar and ask about it.

---

## Dependencies

All listed in `requirements.txt` and installed in `.venv`:
- `streamlit` — UI
- `pdfplumber` — PDF text extraction
- `langchain`, `langchain-openai`, `langchain-community`, `langchain-text-splitters` — AI pipeline
- `faiss-cpu` — vector search
- `openai` — API client (used via OpenRouter)
- `python-dotenv` — loads API key from `.env` file

---

## Security Note

> ⚠️ Never commit your `.env` file or paste your API key directly in code. The `.gitignore` already excludes `.env` so your key stays safe.
