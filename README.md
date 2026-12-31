# Local AI Agent

A command-line assistant that answers questions about a pizza restaurant using its customer reviews. It uses retrieval-augmented generation (RAG), with both the language model and the embeddings running locally through [Ollama](https://ollama.com), so no API key is needed.

## How it works

1. `vector.py` loads 123 reviews from a CSV file, embeds them with `mxbai-embed-large`, and stores them in a Chroma database.
2. When you ask a question, the retriever finds the 5 most relevant reviews.
3. `main.py` passes those reviews and your question to `llama3.2`, which writes the answer.

## Requirements

- Python 3.12 (the version used in development)
- [Ollama](https://ollama.com), installed and running

## Setup

Clone the repository:

```bash
git clone https://github.com/AniketZade/LocalAIAgent.git
cd LocalAIAgent
```

Create and activate a virtual environment. Use a new one named `.venv`, because the `venv` folder in this repository is tied to the Windows machine it was created on.

```bash
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS / Linux
source .venv/bin/activate
```

Install the dependencies and download the models:

```bash
pip install -r requirements.txt
ollama pull llama3.2
ollama pull mxbai-embed-large
```

## Usage

```bash
python main.py
```

Type a question at the prompt, or `q` to quit. For example:

```text
Ask your question (q to quit): How is the pizza crust?
```

## Using your own reviews

1. Replace `realistic_restaurant_reviews.csv` with a file that has the columns `Title`, `Date`, `Rating` and `Review`.
2. Delete the `chrome_langchain_db` folder. The reviews are only embedded when this folder doesn't exist.
3. Run `python main.py` to rebuild the database.

If your reviews aren't about a pizza restaurant, update the prompt in `main.py` too.

## Project structure

| Path | Purpose |
|---|---|
| `main.py` | Prompt, model and question loop |
| `vector.py` | Embeds the reviews and sets up the retriever |
| `realistic_restaurant_reviews.csv` | Review data |
| `chrome_langchain_db/` | Saved Chroma database |
| `requirements.txt` | Python dependencies |
