# LLM Wiki: Concept Graph Knowledge Base - ON ATTENTION IS ALL YOU NEED PAPER 

An experimental notebook (`Wiki_LLM-v1.pynb`) that ingests unstructured text and builds an interlinked, concept-based wiki using Large Language Models (Gemini).

## The Core Concept: Why a Wiki?

### The Problem with Standard RAG
Standard RAG (Retrieval-Augmented Generation) works by chopping documents into small chunks and searching them based on vector similarity. While great for finding specific facts, it struggles with **complex, cross-topic questions**. 

Because standard RAG only sees fragmented chunks of text, it loses the "big picture". If a user asks a question that requires understanding how Topic A relates to Topic B, standard RAG often fails to retrieve the necessary pieces because it doesn't understand the underlying relationships.

### The LLM Wiki Solution
Instead of just slicing text into isolated chunks, this notebook uses an LLM as an active "librarian" to process the raw text and build a structured Knowledge Graph.

1. **Entity Extraction**: The LLM reads the raw text and identifies key entities, processes, and concepts.
2. **Page Generation**: For every concept it finds, it writes a dedicated, standalone "Wiki Page". This page serves as the ground truth for that specific topic.
3. **Cross-Referencing**: Crucially, the LLM is instructed to link these pages together using markdown syntax.

This results in a dynamic network of information. When a user asks a question, the system doesn't just blindly search chunks—it can traverse the wiki links to pull in related context, resulting in much smarter, more comprehensive answers.

## Features
- **Automated Concept Extraction**: Feed it raw text, and it identifies the main topics and entities automatically.
- **Bilingual Summaries**: Generates a structured summary page for each concept in both English and any Language.
- **Smart Cross-Referencing**: Automatically links pages together based on their contextual relationships.
- **Knowledge Graph Visualization**: Renders a visual map of your data using NetworkX, allowing you to see how different concepts cluster together.
- **Token Tracking**: Includes a custom token counter to monitor Gemini API usage and estimate costs during the ingestion phase.

## How to Use
1. Open `llm_wiki.ipynb` in Jupyter Notebook or Google Colab.
2. Provide your Gemini API Key when prompted.
3. Paste your raw source text into the designated input cell.
4. Run the ingestion cells to generate the wiki pages.
5. Use the provided query functions to test how the system retrieves information using the wiki links.
6. Run the visualization cell to plot your Knowledge Graph.

## Requirements
- `google-generativeai`
- `networkx`
- `matplotlib`
- `IPython`
- `pandas`
