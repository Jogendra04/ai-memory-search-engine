# AI Memory Search Engine

An AI-powered personal knowledge management application that allows users to upload PDF documents, store personal memories, perform semantic searches, and generate context-aware answers using Retrieval-Augmented Generation (RAG).

**Live Application:** https://ai-memory-search-engine.vercel.app/

---

## Overview

AI Memory Search Engine is a full-stack application designed to help users organize, search, and retrieve personal information using AI.

Users can register, log in, upload PDF documents, and save personal memories. The application extracts text from documents, divides it into smaller chunks, generates vector embeddings, and stores them in Qdrant.

When a user asks a question, the application performs semantic search to retrieve relevant information from their documents and memories. The retrieved context is passed to a language model to generate a context-aware response.

The project initially used Llama 3 during development and was later integrated with Google Gemini for production response generation. Qdrant was hosted locally using Docker during development and migrated to Qdrant Cloud for production deployment.

## Features

- **User Authentication:** User registration and login using JWT authentication.
- **PDF Document Upload:** Upload and manage PDF documents.
- **Personal Memory Management:** Add, view, search, and delete personal memories.
- **Document Processing:** Extract text from uploaded PDFs and divide it into smaller chunks.
- **Embedding Generation:** Convert document chunks and memories into vector embeddings.
- **Vector Storage:** Store embeddings in Qdrant for efficient similarity-based retrieval.
- **Semantic Search:** Retrieve relevant information based on the meaning of user queries.
- **RAG-Based Chat:** Generate context-aware responses using retrieved information and Google Gemini.
- **User Data Isolation:** Keep users' documents, memories, and search results separated.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend | React.js, JavaScript |
| Backend | FastAPI |
| Relational Database | PostgreSQL |
| Vector Database | Qdrant |
| Local Vector Database | Qdrant with Docker |
| Production Vector Database | Qdrant Cloud |
| Development LLM | Llama 3 |
| Production LLM | Google Gemini |
| Development Embeddings | Ollama, nomic-embed-text |
| AI Architecture | Retrieval-Augmented Generation (RAG) |
| Authentication | JWT |
| Deployment | Vercel, Render, Qdrant Cloud |

## System Architecture

```text
                    User
                     |
                     v
              React.js Frontend
                     |
                     v
               FastAPI Backend
                     |
          +----------+-----------+
          |                      |
          v                      v
      PostgreSQL            Document & Memory
       Database                Processing
          |                      |
          |                      v
          |                 Text Chunking
          |                      |
          |                      v
          |              Embedding Generation
          |                      |
          |                      v
          |                 Qdrant Cloud
          |                      |
          |                      v
          |                Semantic Search
          |                      |
          |                      v
          |                Retrieved Context
          |                      |
          |                      v
          |                 Google Gemini
          |                      |
          |                      v
          +--------------> AI Response
                                 |
                                 v
                           React Frontend
```

## How It Works

### 1. User Authentication

Users can register and log in securely. JWT authentication protects application endpoints and ensures users access their own information.

### 2. Document and Memory Ingestion

Users upload PDF documents or add personal memories through the React frontend. The FastAPI backend handles the requests and processes the submitted information.

### 3. Text Extraction and Chunking

Text is extracted from uploaded PDF documents and divided into smaller chunks to make embedding generation and information retrieval more efficient.

### 4. Embedding Generation

The processed text chunks and personal memories are converted into vector embeddings. During development, Ollama with the `nomic-embed-text` model was used.

### 5. Vector Storage

The generated embeddings are stored in Qdrant.

- **Development:** Qdrant hosted locally using Docker.
- **Production:** Qdrant Cloud used for managed vector storage.

### 6. Semantic Search

When a user submits a query, the application searches the vector database to retrieve relevant information based on semantic similarity.

### 7. RAG-Based Response Generation

The retrieved context is passed to the language model to generate a relevant answer.

- **Development:** Llama 3.
- **Production:** Google Gemini.

The generated response is returned to the frontend and displayed to the user.

## Project Structure

```text
ai-memory-search-engine/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   ├── auth.py
│   │   │   ├── chat.py
│   │   │   ├── documents.py
│   │   │   ├── home.py
│   │   │   ├── memory.py
│   │   │   ├── search.py
│   │   │   └── upload.py
│   │   │
│   │   ├── database/
│   │   ├── models/
│   │   ├── schemas/
│   │   ├── services/
│   │   └── ...
│   │
│   ├── main.py
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   └── ...
│   ├── package.json
│   └── ...
│
├── docker-compose.yml
└── README.md
```

## Deployment

The application is deployed using the following services:

| Component | Platform |
|---|---|
| Frontend | Vercel |
| Backend | Render |
| Production Vector Database | Qdrant Cloud |

**Live Application:** https://ai-memory-search-engine.vercel.app/

## Key Learnings

Through this project, I gained practical experience in:

- Building full-stack applications using React.js and FastAPI.
- Implementing JWT-based authentication and user-specific data access.
- Working with PostgreSQL and vector databases.
- Building PDF processing and text chunking pipelines.
- Generating and storing vector embeddings.
- Implementing semantic search using Qdrant.
- Building Retrieval-Augmented Generation workflows.
- Integrating LLMs into backend applications.
- Hosting Qdrant locally using Docker.
- Connecting applications to Qdrant Cloud for production.
- Deploying frontend and backend services independently.

## Future Improvements

- Support additional document formats.
- Improve retrieval accuracy using reranking techniques.
- Introduce advanced document filtering and organization.
- Enhance conversation history and memory retrieval.
- Improve response quality through retrieval optimization.

## Author

**Vajrala Jogendra Venkata Abhishek**

- GitHub: https://github.com/Jogendra04
- LinkedIn: https://www.linkedin.com/in/v-j-venkata-abhishek/