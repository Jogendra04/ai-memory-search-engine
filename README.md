# AI Memory Search Engine

An AI-powered personal knowledge management application that allows users to upload PDF documents, store personal memories, perform semantic searches, and generate context-aware answers using Retrieval-Augmented Generation (RAG).

**Live Application:** https://ai-memory-search-engine.vercel.app/

---

## Overview

AI Memory Search Engine is a full-stack application designed to help users organize, search, and retrieve their personal information using AI.

Users can register, log in, upload PDF documents, and save personal memories. The application processes this information by extracting text, splitting it into smaller chunks, generating vector embeddings, and storing them in a Docker-hosted Qdrant vector database.

When a user asks a question, the application performs semantic search to retrieve relevant information from their documents and memories. The retrieved context is then passed to Google Gemini to generate a relevant, context-aware response.

The project initially used Llama 3 during development and was later integrated with Google Gemini for production response generation.

## Features

- **User Authentication:** User registration and login with JWT-based authentication.
- **PDF Document Upload:** Upload and manage personal PDF documents.
- **Personal Memory Management:** Add, view, and delete personal memories.
- **Document Processing:** Extract text from uploaded PDFs and divide it into smaller chunks.
- **Embedding Generation:** Generate vector embeddings from document chunks and personal memories.
- **Vector Storage:** Store embeddings in Qdrant hosted using Docker.
- **Semantic Search:** Retrieve relevant information based on the meaning of user queries.
- **RAG-Based Chat:** Generate context-aware answers using retrieved information and Google Gemini.
- **User Data Isolation:** Maintain separation of users' documents, memories, and search results.

## Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Frontend | React.js, JavaScript |
| Backend | FastAPI |
| Relational Database | PostgreSQL |
| Vector Database | Qdrant |
| Vector Database Hosting | Docker |
| LLMs | Llama 3 (development), Google Gemini (production) |
| Embedding Model | nomic-embed-text |
| Embedding Runtime | Ollama |
| AI Architecture | Retrieval-Augmented Generation (RAG) |
| Authentication | JWT |
| Deployment | Vercel, Render |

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
          +---------+----------+
          |                    |
          v                    v
      PostgreSQL          Document & Memory
       Database              Processing
          |                    |
          |                    v
          |             Text Chunking
          |                    |
          |                    v
          |            Embedding Generation
          |                    |
          |                    v
          |              Qdrant
          |          (Docker Hosted)
          |                    |
          |                    v
          |             Semantic Search
          |                    |
          |                    v
          |            Relevant Context
          |                    |
          |                    v
          |             Google Gemini
          |                    |
          |                    v
          +------------> AI Response
                               |
                               v
                         React Frontend
```

## How It Works

### 1. User Authentication

Users can register and log in securely. JWT authentication protects application endpoints and ensures that users access their own information.

### 2. Document and Memory Ingestion

Users can upload PDF documents and add personal memories through the React frontend. The backend handles document processing and memory storage.

### 3. Text Extraction and Chunking

Text is extracted from uploaded PDF documents and divided into smaller chunks. This makes it easier to generate embeddings and retrieve relevant information.

### 4. Embedding Generation

The processed text chunks and memories are converted into vector embeddings using Ollama with the `nomic-embed-text` model in the development setup.

### 5. Vector Storage Using Qdrant

The generated embeddings are stored in Qdrant, hosted using Docker. Qdrant enables efficient similarity-based search across the stored information.

### 6. Semantic Search

When users submit a query, the application generates a query embedding and searches Qdrant for relevant information based on semantic similarity.

### 7. RAG-Based Response Generation

The retrieved document and memory context is passed to the language model. Llama 3 was used during development, while Google Gemini was integrated for production response generation.

The model uses the retrieved context to generate a relevant answer for the user.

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
| Vector Database | Qdrant hosted using Docker |

**Live Application:** https://ai-memory-search-engine.vercel.app/

## Key Learnings

- Developed a full-stack application using React.js and FastAPI.
- Implemented JWT-based user authentication.
- Worked with relational and vector databases.
- Built PDF processing and text chunking pipelines.
- Generated and stored vector embeddings.
- Implemented semantic search using Qdrant.
- Built a Retrieval-Augmented Generation pipeline.
- Integrated LLMs into a backend application.
- Used Docker to host and manage Qdrant.
- Deployed frontend and backend services.

## Future Improvements

- Support additional document formats.
- Improve retrieval accuracy using reranking techniques.
- Add advanced conversation history management.
- Introduce document categorization and filtering.
- Improve memory retrieval and personalization.

## Author

**Vajrala Jogendra Venkata Abhishek**

- GitHub: https://github.com/Jogendra04
- LinkedIn: https://www.linkedin.com/in/v-j-venkata-abhishek/
