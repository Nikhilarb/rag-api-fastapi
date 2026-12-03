# Build a RAG API with FastAPI

## Project Overview

A locally running Retrieval-Augmented Generation (RAG) API built using Python, FastAPI, ChromaDB and Ollama.

The application retrieves relevant information from a custom knowledge base and uses that context to generate AI-powered responses. It also supports multiple user profiles through document ingestion and metadata-based filtering.

**Project Status:** Completed  
**Completed:** December 2026  
**Project Type:** Guided hands-on project — NextWork

## Project Objectives

- Understand how Retrieval-Augmented Generation works.
- Build a local AI-powered REST API.
- Convert unstructured text into vector embeddings.
- Implement semantic search using a vector database.
- Generate context-grounded AI responses.
- Support multiple user profiles through metadata filtering.

## Technologies Used

| Technology | Purpose |
|---|---|
| Python 3.13 | Backend development |
| FastAPI | REST API development |
| Uvicorn | Local development server |
| ChromaDB | Persistent vector database |
| Ollama | Local AI model execution |
| nomic-embed-text | Text embedding generation |
| Qwen 2.5 (0.5B) | AI response generation |
| Pydantic | Request data validation |
| Swagger UI | API testing and documentation |

## Architecture

```text
Profile Documents
       |
       v
Text Chunking
       |
       v
Embedding Model (nomic-embed-text)
       |
       v
ChromaDB Vector Database
       |
       v
Semantic Search and Metadata Filtering
       |
       v
Retrieved Context + User Question
       |
       v
Local LLM (Qwen 2.5)
       |
       v
Context-Grounded AI Response
```

## Key Features

- Local AI model execution using Ollama.
- Persistent vector storage using ChromaDB.
- Text chunking and embedding generation.
- Semantic similarity search.
- Context-grounded AI response generation.
- REST API development using FastAPI.
- Dynamic document ingestion.
- Multi-user document retrieval using metadata filtering.
- Request validation using Pydantic.
- Interactive API testing using Swagger UI.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /ask | Retrieve relevant context and generate an AI response |
| POST | /documents | Ingest new user profile documents into the knowledge base |

## Project Implementation

### 1. Local AI Environment

- Configured a Python virtual environment.
- Installed and configured Ollama.
- Used Qwen 2.5 for local response generation.
- Compared AI responses with and without additional context.

### 2. Knowledge Base Construction

- Loaded profile information from a text document.
- Split the document into smaller chunks.
- Converted text chunks into vector embeddings.
- Stored embeddings in a persistent ChromaDB collection.

### 3. RAG API Development

- Built a REST API using FastAPI.
- Implemented semantic retrieval from ChromaDB.
- Combined retrieved context with user questions.
- Generated context-grounded responses using the local language model.

### 4. Multi-User Extension

- Implemented a document ingestion endpoint.
- Added request validation using Pydantic.
- Associated documents with user-specific metadata.
- Implemented metadata filtering for user-specific retrieval.

### 5. API Testing

- Tested API endpoints using Swagger UI.
- Verified document ingestion.
- Tested question answering with and without user-specific filtering.
- Reviewed retrieved context and generated responses.

## Challenges and Solutions

The main challenge was configuring the local development environment and installing the required dependencies.

Using an isolated Python virtual environment helped manage dependencies and maintain a dedicated project environment.

## Key Learnings

- Retrieval-Augmented Generation (RAG)
- Vector embeddings and vector databases
- Semantic search and context retrieval
- Python backend development
- REST API development and testing
- Local LLM integration
- Request validation
- Metadata-based document filtering
- Python environment and dependency management

## Skills Demonstrated

Python | FastAPI | REST APIs | ChromaDB | Ollama | RAG | Vector Databases | Semantic Search | LLM Integration | API Testing | Pydantic | AI Application Development
## Repository Structure

```text
rag-api-fastapi/
├── .gitignore
├── README.md
├── build_knowledge_base.py
├── main.py
├── requirements.txt
├── profile.example.txt
└── Build a RAG API with FastAPI.pdf
```

## Getting Started

### Prerequisites

- Python 3.13
- Ollama installed and running

### 1. Create a Python virtual environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### 2. Install Python dependencies

```bash
pip install -r requirements.txt
```

### 3. Download the required AI models

```bash
ollama pull nomic-embed-text
ollama pull qwen2.5:0.5b
```

### 4. Prepare the sample profile

Copy the fictional sample profile to the filename expected by the knowledge base script.

```bash
cp profile.example.txt profile.txt
```

### 5. Build the knowledge base

```bash
python build_knowledge_base.py
```

### 6. Start the FastAPI application

```bash
uvicorn main:app --reload
```

### 7. Access the interactive API documentation

Open the following URL in your browser:

http://127.0.0.1:8000/docs

Use Swagger UI to test the available API endpoints.

## Sample Test Questions

The repository includes a fictional profile for testing semantic retrieval and AI-generated responses.

- Where is Oliver Bennett based?
- What did Oliver study?
- Which camera does Oliver use?
- What animals did Oliver photograph in Iceland?
- What are Oliver's future goals?

## Project Documentation

The complete project walkthrough, implementation details and testing screenshots are available here:

[View Project Documentation (PDF)](Build%20a%20RAG%20API%20with%20FastAPI.pdf)

## Data Privacy

The sample profile contains fictional information. Local databases, personal profile data, virtual environments and Python cache files are excluded from version control through the .gitignore configuration.

## Future Improvements

- Implement authentication and authorization.
- Add structured logging and error handling.
- Support additional document formats.
- Introduce automated API tests.
- Evaluate retrieval quality and response accuracy.
- Explore Docker-based deployment.
- Explore cloud deployment options.

## Limitations

This project is a local development prototype. Metadata filtering supports user-specific retrieval but does not replace authentication or authorization.

## Acknowledgements

This project was completed as part of the NextWork guided hands-on learning experience, including its multi-user extension.

## Author

Nikhila Reddy

IT Infrastructure | AWS Cloud | Data Analytics | AI-Enabled Applications
