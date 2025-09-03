# Context-Aware Question Answering with RAG + Llama 2
This notebook demonstrates how to build a Retrieval-Augmented Generation (RAG) pipeline using Llama 2.
RAG improves large language models by retrieving relevant context from documents before generating a response, making answers more accurate, grounded, and reliable.

📌 What the Notebook Does

Loads and processes documents

Splits them into chunks for efficient retrieval

Creates vector embeddings and stores them in a retriever (e.g., FAISS/Chroma)

Takes a user query and retrieves the top-k relevant chunks

Passes both the query and retrieved context to Llama 2

Generates a context-aware answer

🚀 Steps in the Notebook

Install & Import Libraries – Load required dependencies.

Load Documents – Add your dataset or knowledge base.

Text Chunking – Split documents into smaller, retrievable pieces.

Create Embeddings – Convert text into embeddings using a sentence transformer.

Build Retriever – Store embeddings in FAISS/Chroma for similarity search.

Query + Retrieval – Retrieve relevant chunks for a given question.

Llama 2 Response Generation – Generate final answers grounded in retrieved context. 

Example

Query:

What is Retrieval-Augmented Generation?


Answer:

Retrieval-Augmented Generation (RAG) is a method that enhances large language models 
by combining them with a retriever that fetches relevant knowledge. 
This helps improve factual accuracy and reduce hallucinations.
