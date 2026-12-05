
# Lee Kuan Yew-Inspired Historical Chatbot

A locally deployed AI chatbot that uses Retrieval-Augmented Generation (RAG) and persona-based prompt engineering to simulate conversational responses inspired by Lee Kuan Yew's documented communication style and historical perspectives.

## Features

- Retrieval-Augmented Generation (RAG)
- Historical knowledge retrieval from the National Archives of Singapore
- Persona-based response generation
- Local LLM inference using LM Studio
- Semantic search using FAISS
- Langflow-based workflow orchestration

## Technology Stack

- Python
- Langflow
- LM Studio
- Llama 3.2 1B Instruct
- Nomic Embed Text v1.5
- FAISS

## Data Sources

The knowledge base is designed around publicly accessible historical records from the National Archives of Singapore (NAS), including speeches, interviews, and other relevant archival documents.

Source: https://www.nas.gov.sg/archivesonline/

## Architecture

The application consists of two main workflows:

1. Knowledge Ingestion: Collects, processes, chunks, and embeds historical documents into FAISS.
2. Conversational Retrieval: Retrieves relevant historical passages and generates persona-inspired responses using a local language model.

## Requirements

- Windows
- Python
- LM Studio
- Langflow
- 8 GB RAM (minimum project development configuration)

## Setup

1. Clone this repository.
2. Create and activate a Python virtual environment.
3. Install the required dependencies.
4. Install and configure LM Studio.
5. Download the required chat and embedding models.
6. Start the LM Studio local API server.
7. Import the Langflow workflows.
8. Prepare the historical documents and build the FAISS index.
9. Run the chatbot workflow.

## Disclaimer

This project is an AI historical simulation inspired by documented materials associated with Lee Kuan Yew. It does not represent Lee Kuan Yew himself, and generated responses should not be interpreted as authentic statements or personal opinions.
