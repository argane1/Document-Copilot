# 🚀 Document Copilot

A full-stack AI-powered document assistant that enables users to upload financial documents (10-K, 10-Q, 8-K) and ask intelligent questions with grounded, citable answers. Built with a backend-first approach using **FastAPI**, **React**, and **Supabase**, this application demonstrates enterprise-grade architecture with streaming responses, RAG-based retrieval, and comprehensive authentication flows.

---

## 📦 Technologies

### Backend Stack
* **Python 3.12+** with [`uv`](https://docs.astral.sh/uv/) for dependency management
* [`FastAPI`](https://fastapi.tiangolo.com/) for high-performance async API
* [`SQLAlchemy`](https://www.sqlalchemy.org/) with async support for ORM
* [`Pydantic`](https://docs.pydantic.dev/) for schema validation and data models
* [`Supabase`](https://supabase.com/) for authentication and database storage
* [`pgvector`](https://github.com/pgvector/pgvector) for vector embeddings
* [`OpenAI`](https://openai.com/) SDK for LLM integration
* [`structlog`](https://structlog.readthedocs.io/) for structured logging
* [`Alembic`](https://alembic.sqlalchemy.org/) for database migrations

### Frontend Stack
* [`React`](https://react.dev/) 19.2+ with modern hooks
* [`TypeScript`](https://www.typescriptlang.org/) for type safety
* [`Vite`](https://vitejs.dev/) for fast build tooling and HMR
* [`Tailwind CSS`](https://tailwindcss.com/) with [`shadcn/ui`](https://ui.shadcn.com/) components
* [`React Router`](https://reactrouter.com/) for client-side routing
* [`AI SDK`](https://sdk.vercel.ai/) for AI stream handling
* [`Lucide React`](https://lucide.dev/) for iconography
* [`Marked`](https://marked.js/) and [`react-markdown`](https://github.com/remarkjs/react-markdown) for markdown rendering
* [`Supabase JS`](https://supabase.com/docs/guides/javascript) for client SDK

### Development Tools
* [`pytest`](https://docs.pytest.org/) for testing
* [`ruff`](https://docs.astral.sh/ruff/) for linting and code formatting
* [`Docker`](https://www.docker.com/) for containerization
* [`ESLint`](https://eslint.org/) for code quality

---

## 🦄 Features

Here is what you can accomplish with **Document Copilot**:

* **📄 Document Ingestion:** Upload financial documents (10-K, 10-Q, 8-K) and have them automatically processed into structured chunks with metadata including ticker, filing date, and source URLs.

* **💬 AI-Powered Q&A:** Ask natural language questions about your documents and receive grounded answers sourced directly from the uploaded content with verifiable citations.

* **🧵 Thread Management:** Create and manage multiple conversation threads, each maintaining its own context and message history for organized discussions.

* **📑 Citation Context:** Navigate through cited document chunks with contextual navigation (previous/next/anchor) to explore the source material that supports each answer.

* **🔐 Secure Authentication:** Built-in user signup and login flows powered by Supabase Auth, with protected routes and token-based API authentication.

* **⚡ Streaming Responses:** Real-time streaming of AI responses using Server-Sent Events (SSE) for smooth, interactive chat experiences.

* **📊 Table Context:** Automatically extract and display table data from financial documents, including markdown representation and metadata like units and table indices.

---

## 🎯 Keyboard Shortcuts

*(Delete this section if the project does not use shortcuts)*

Speed up your workflow with these keyboard shortcuts:

* **`/` in chat:** Trigger AI response stream
* **`Ctrl + K`:** Open command palette (VS Code)
* **`Ctrl + S`:** Save current file
* **`Ctrl + F`:** Find in current file
* **`Ctrl + P`:** Quick file navigation

---

## ⏳ The Process

The development of Document Copilot followed a deliberate **backend-first** approach, ensuring a solid foundation before building the user-facing interface. This methodology prioritizes data integrity, API design, and authentication before introducing UI complexity.

### Phase 1: Backend Architecture & Database Design

The journey began with establishing the backend infrastructure. I started by designing the SQLAlchemy database models, creating core entities including `User`, `Thread`, `Message`, `Document`, and `DocumentChunk`. Each model was carefully structured to support the application's core functionality—managing conversation threads and document chunks with rich metadata.

The database schema was built with async SQLAlchemy, leveraging PostgreSQL's strengths for high-concurrency workloads. I implemented foreign key relationships to maintain data integrity between threads and messages, and between documents and their chunks. The `DocumentChunk` model was particularly important, as it stores the actual content pieces extracted from uploaded documents along with metadata like `ticker`, `company_name`, `filing_date`, and `source_url`.

For vector search capabilities, I integrated `pgvector` to store embeddings for semantic search. This enabled the retrieval system to find relevant document chunks based on query similarity, which is critical for accurate RAG (Retrieval-Augmented Generation) responses.

### Phase 2: API Layer & Authentication

With the database foundation in place, I built the FastAPI endpoints that expose the application's functionality. The API was organized into logical routers:

- **Auth Router:** Handles user authentication endpoints (`GET /me` for current user info)
- **Chat Router:** Manages thread lifecycle operations and message handling

The authentication layer leveraged Supabase's built-in auth system, with JWT tokens validated on every API request. I implemented dependency injection patterns using `Depends()` to create reusable authentication checks, ensuring secure access to protected resources.

The `/chat` router exposed several critical endpoints:
- `GET /threads` - List all user threads
- `POST /threads` - Create a new conversation thread
- `GET /threads/{thread_id}/messages` - Retrieve message history
- `POST /stream` - Stream AI responses as Server-Sent Events
- `GET /citations/{chunk_id}/context` - Fetch surrounding context for cited chunks
- `DELETE /threads/{thread_id}` - Delete a thread

Each endpoint followed FastAPI best practices with proper response models, error handling, and dependency injection for authentication.

### Phase 3: Retrieval & RAG System

The retrieval system was a critical component, designed to power the AI's ability to answer questions grounded in document content. I implemented a `DocumentRetriever` that combines multiple strategies:

1. **Embedding-based retrieval:** Uses vector similarity to find relevant chunks
2. **Keyword-based retrieval:** Extracts keywords from queries for additional relevance scoring
3. **Fusion retrieval:** Combines both approaches for optimal results

The `retrieval/fusion.py` module orchestrates these strategies, while `retrieval/queries.py` handles query preprocessing and keyword extraction. The `retrieval/embeddings.py` module manages the embedding generation and search operations.

### Phase 4: Chat Orchestration & Streaming

The chat orchestration layer sits at the heart of the AI interaction flow. The `chat/orchestrator.py` module implements the `run_turn` function, which coordinates the entire conversation turn:

1. Retrieves relevant document chunks based on the user's query
2. Constructs a prompt with context from retrieved chunks
3. Sends the prompt to the LLM via OpenAI
4. Streams the response back to the client as Server-Sent Events

The `chat/streaming.py` module handles the SSE response format, ensuring smooth, real-time delivery of the AI's response tokens. This streaming approach provides immediate feedback to users and reduces perceived latency.

### Phase 5: Frontend Development

Once the backend was fully operational, I shifted focus to the frontend implementation. The React application was structured with clear separation of concerns:

- **Pages:** High-level route components (`Login`, `SignUp`, `ChatEmptyPage`, `ChatThreadPage`)
- **Components:** Reusable UI elements (`AuthLayout`, `ProtectedRoute`, `Logo`, chat components)
- **Hooks:** Custom React hooks for state management (`useThreads`, `useChatTransport`, `useSession`)
- **Libraries:** Shared utilities for API calls, error handling, and formatting

The `hooks/useThreads.ts` hook manages the thread state, handling CRUD operations through the backend API. The `hooks/useChatTransport.ts` hook wraps the AI SDK's `streamText` function, providing a clean interface for streaming responses.

### Phase 6: UI Polish & Integration

The final phase focused on integrating all components and polishing the user experience. I implemented:

- Responsive layouts using Tailwind CSS utility classes
- shadcn/ui components for consistent design language
- Loading states and error boundaries for robust error handling
- Markdown rendering with `marked` and `react-markdown` for formatted responses
- Citation navigation UI for exploring document context

The `components/ui/` directory contains all reusable shadcn components, while `components/chat/` holds chat-specific UI elements like message bubbles, citation cards, and streaming indicators.

### Phase 7: Testing & Validation

Throughout development, I maintained a focus on code quality and reliability. The backend includes pytest test markers for integration tests that require live credentials, while the frontend uses ESLint with React-specific rules to catch common issues early.

---

## 🧠 What I Learned

Building this application deepened my understanding of complex architectural patterns and full-stack software engineering.

### 🧠 **Retrieval-Augmented Generation (RAG) Architecture**
* **Semantic retrieval with embeddings:** Learned how to implement vector-based similarity search using pgvector, understanding the importance of embedding quality and dimension matching between query and document chunks. This skill is critical for building accurate AI assistants that can find relevant context without hallucinating.

### ⚙️ **Server-Sent Events (SSE) for Streaming**
* **Real-time response streaming:** Mastered the implementation of streaming responses using FastAPI's `StreamingResponse` with SSE format. Understanding how to properly chunk and stream tokens to the client is essential for creating responsive AI applications that provide immediate feedback.

### 🛡️ **Authentication & Authorization Patterns**
* **JWT-based auth with Supabase:** Deepened knowledge of JWT token validation, dependency injection for auth checks, and implementing protected routes. This includes understanding token propagation from frontend to backend and secure session management.

### 📐 **Database Schema Design for Document Processing**
* **Structured chunking with metadata:** Learned how to design database schemas that support document processing workflows, including foreign key relationships, metadata storage, and efficient querying for RAG operations. Understanding the trade-offs between denormalization and normalization for AI workloads.

### 🧪 **Full-Stack State Management**
* **React hooks for API integration:** Gained expertise in creating custom hooks (`useThreads`, `useChatTransport`) that abstract away API complexity while maintaining type safety. This pattern reduces boilerplate and creates a more maintainable codebase.

### 🎨 **shadcn/ui Component Composition**
* **Accessible UI composition:** Learned how to compose accessible, responsive UI components using Radix UI primitives under the hood. Understanding component composition patterns and maintaining design consistency across a large codebase.

### 📊 **Table Context Extraction**
* **Metadata-driven table rendering:** Discovered techniques for extracting and displaying tabular data from unstructured documents, including parsing table structures, storing metadata like units and indices, and rendering markdown tables in the chat interface.

### 🔄 **Orchestrator Pattern for AI Workflows**
* **Multi-step AI pipeline coordination:** Mastered the orchestrator pattern for coordinating complex AI workflows involving retrieval, prompt construction, LLM invocation, and response streaming. This pattern is essential for building reliable AI applications.

### 📈 **Overall Growth**

This project significantly broadened my engineering capabilities, particularly in full-stack AI application development. I developed proficiency in backend API design with FastAPI, frontend development with modern React patterns, and full-stack authentication flows. The experience reinforced the importance of starting with a solid backend foundation—proper database schema, robust API contracts, and secure authentication—before layering on UI complexity. I also gained practical experience with RAG architectures, streaming responses, and the integration of third-party AI services. These skills are directly transferable to building production-grade AI applications that require reliable data retrieval, real-time user feedback, and secure user management. The project also strengthened my understanding of code organization, testability, and the importance of structured logging for debugging AI workflows.