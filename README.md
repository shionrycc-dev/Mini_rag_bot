# Mini RAG Bot

A small question-answering bot that answers from my own notes instead of guessing. It uses RAG (Retrieval-Augmented Generation).

## How it works
1. **Embed:** each note is turned into numbers using `sentence-transformers` (all-MiniLM-L6-v2)
2. **Retrieve:** the question is embedded too, and the closest notes are found with cosine similarity
3. **Generate:** the best notes and the question are given to `flan-t5-base`, which writes the answer using only that context

## Example
**Question:** How do I cook nasi lemak?
**Answer:** [paste your bot's answer]

## What I tried
- Changed `top_k` from 2 to [your value]: [what happened]
- Asked a question the notes can't answer ("[your question]"): [what the bot did]


## Limitations
- `flan-t5-base` is a small model, so answers can be short or wrong
- It only knows what is in my notes


## What I learned
- how embeddings let the search match meaning instead of exact words
- RAG helps find reletable results as answers

## Tools
Python, sentence-transformers, Hugging Face Transformers, Google Colab

## Next steps
- Load notes from a text file or PDF instead of a hardcoded list
- Try a stronger model
- Add a simple interface
