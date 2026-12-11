<p align="center">
  <strong>AI-Powered Customer Operations. Intelligent Workflows. Better Customer Experiences.</strong>
</p>

<p align="center">
  <a href="https://resolveai-beta-ruby.vercel.app"><strong>🚀 Live Demo</strong></a>
  &nbsp;•&nbsp;
  <a href="https://github.com/JituAndroid1982/resolveai"><strong>GitHub Repository</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Frontend-React%20%2B%20TypeScript-blue" />
  <img src="https://img.shields.io/badge/Backend-FastAPI-009688" />
  <img src="https://img.shields.io/badge/Database-PostgreSQL-336791" />
  <img src="https://img.shields.io/badge/AI-OpenAI-412991" />
  <img src="https://img.shields.io/badge/Deployment-Vercel%20%2B%20Render-black" />
</p>
---

## 📌 Overview

**ResolveAI** is an AI-powered Autonomous Customer Operations Platform designed to help businesses manage and streamline customer support operations through intelligent automation and AI-assisted decision-making.

Modern businesses handle large volumes of customer interactions, support tickets, orders, returns, and refund requests. Managing these operations manually can lead to slower response times, inconsistent decisions, fragmented customer information, and increased operational overhead.

ResolveAI brings these customer operations into a unified platform.

It combines a modern customer operations interface, a structured backend, enterprise-oriented knowledge retrieval, and large language models to assist with customer interactions and operational workflows.

**Core objective:** Transform customer operations from fragmented manual processes into intelligent, connected workflows.

## ✨ Key Features

### 1. Customer Management

- Centralized customer records.
- Customer information and interaction management.
- Organization-based data separation.
- Customer context available across operational workflows.

### 2. AI-Powered Customer Conversations

- Manage customer conversations through a unified interface.
- Generate AI-assisted responses using OpenAI models.
- Maintain conversation and message history.
- Use relevant knowledge-base information to support responses.

### 3. Support Ticket Management

- Centralized support ticket management.
- Track and manage customer support issues.
- Connect support activities with customer information.
- AI-assisted customer support workflows.

### 4. Order Management

- Manage customer order information.
- Retrieve order details through the platform.
- Connect order information with customer support workflows.

### 5. Returns Management

- Manage customer return requests.
- Maintain return-related information.
- Support structured return workflows.

### 6. Refund Policy Intelligence

- Upload and manage refund policy documents.
- Maintain policy versions.
- Extract structured information from refund policies.
- Retrieve relevant policy information for refund-related workflows.

### 7. Refund Evidence Management

- Manage evidence associated with refund assessments.
- Maintain structured refund assessment information.
- Support evidence verification workflows.

### 8. Enterprise Knowledge Base and RAG

ResolveAI incorporates a Retrieval-Augmented Generation (RAG) architecture to provide AI responses grounded in relevant business knowledge.

The knowledge intelligence pipeline includes:

1. Document ingestion.
2. Text extraction and processing.
3. Document chunking.
4. Embedding generation.
5. Vector storage and retrieval.
6. Context-aware AI response generation.

The platform uses FAISS for vector similarity search and OpenAI embedding models for generating document embeddings.

### 9. AI Response Quality and Production Observability

The AI integration includes supporting capabilities for monitoring and controlling response generation:

- Structured AI responses.
- AI provider and model tracking.
- Token usage and cost tracking.
- Response latency monitoring.
- Error handling and retry mechanisms.
- LangSmith tracing integration.

---

## 🏗️ System Architecture

ResolveAI follows a frontend-backend architecture with a relational database and an AI-powered knowledge retrieval layer.

```mermaid
flowchart TD
    A[User / Customer Operations Team]
    B[React + TypeScript Frontend]
    C[FastAPI Backend]
    D[Authentication and Authorization]
    E[Business Services]
    F[PostgreSQL Database]
    G[Knowledge Ingestion Pipeline]
    H[FAISS Vector Store]
    I[OpenAI Models]
    J[LangSmith Observability]

    A --> B
    B --> C
    C --> D
    D --> E
    E <--> F
    E --> G
    G --> H
    E --> I
    H --> I
    I --> J
```

### Architecture Components

| Component       | Responsibility                                   |
| --------------- | ------------------------------------------------ |
| React Frontend  | User interface and customer operations dashboard |
| FastAPI Backend | API layer and business logic                     |
| PostgreSQL      | Structured application data                      |
| FAISS           | Vector similarity search                         |
| OpenAI          | AI responses and embeddings                      |
| LangSmith       | AI tracing and observability                     |
| Vercel          | Frontend deployment                              |
| Render          | Backend deployment                               |

---

## 🧠 AI and RAG Technology

ResolveAI uses cloud-based AI models rather than relying on local LLM inference.

**AI generation**

- Model: OpenAI GPT-4o-mini

**Embeddings**

- Model: OpenAI text-embedding-3-small

**Vector database**

- FAISS

**Tracing**

- LangSmith

The RAG architecture retrieves relevant information from the business knowledge base and supplies that context to the language model during response generation.

This helps ground AI-generated responses in the information available to the business rather than relying exclusively on the model's general knowledge.

---

## 🛠️ Technology Stack

### Frontend

- React
- TypeScript
- Vite
- Tailwind CSS

### Backend

- Python
- FastAPI
- SQLAlchemy
- Alembic
- Pydantic

### Database and Retrieval

- PostgreSQL
- FAISS
- Vector embeddings

### Artificial Intelligence

- OpenAI GPT-4o-mini
- OpenAI text-embedding-3-small
- Retrieval-Augmented Generation (RAG)
- LangSmith

### Deployment

- Vercel — Frontend
- Render — Backend
- Managed PostgreSQL — Database

---

## 🔐 Security and Data Management

The application includes:

- User authentication.
- Role-based authorization.
- Organization-level data separation.
- Secure password hashing.
- JWT-based authentication.
- Refresh-session management.

Production security configuration and access controls should be reviewed before onboarding external customers.

---

## 🚀 Live Application

**Explore the deployed ResolveAI application:**

### [Open ResolveAI — Live Demo](https://resolveai-beta-ruby.vercel.app)

The application is deployed using:

- **Frontend:** Vercel
- **Backend:** Render
- **Database:** PostgreSQL

The live application can be accessed through a modern desktop or mobile browser.

---

## 💻 Local Development

### Prerequisites

- Python
- Node.js and npm
- PostgreSQL
- OpenAI API key

### Project Structure

```text
resolveai/
│
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── models/
│   │   ├── schemas/
│   │   └── services/
│   ├── alembic/
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── .env.example
└── README.md
```

### Setup

1. Clone the repository.
2. Configure the backend environment and dependencies.
3. Configure PostgreSQL and the required environment variables.
4. Configure the frontend dependencies.
5. Start the FastAPI backend and React frontend.

**Configuration:** Use `.env.example` as the reference for required environment variables. Never commit actual API keys, database passwords, JWT secrets, or other credentials.

---

## 🗺️ Project Roadmap

ResolveAI has been developed in focused implementation phases:

- [x] Core platform and backend foundation.
- [x] Database integration and migrations.
- [x] Enterprise knowledge-base ingestion and RAG.
- [x] AI-powered response generation.
- [x] AI response quality and observability.
- [x] Frontend and backend integration.
- [x] Cloud deployment.
- [ ] Additional production hardening.
- [ ] Client onboarding and demo workflows.

---

## 🎯 Project Objective

ResolveAI is being developed as a practical demonstration of how modern AI technologies can be integrated into real business operations.

The project brings together:

- Full-stack application development.
- API and database architecture.
- Multi-organization application design.
- LLM integration.
- Retrieval-Augmented Generation.
- Vector search.
- AI response monitoring.
- Cloud deployment.

The long-term objective is to evolve ResolveAI into a scalable platform that helps businesses improve customer service efficiency and automate repetitive customer operations.

---

## 👨‍💻 Author

**ResolveAI — Autonomous Customer Operations Platform**

Developed as an AI-powered full-stack portfolio project.

**Repository:**
[https://github.com/JituAndroid1982/resolveai](https://github.com/JituAndroid1982/resolveai)

**Live Application:**
[https://resolveai-beta-ruby.vercel.app](https://resolveai-beta-ruby.vercel.app)

---

\<p align="center">   \<strong>ResolveAI — Making Customer Operations More Intelligent.\</strong> \</p>


---

# ResolveAI — Application Screenshots

## Login
![Login](login.png)

## Dashboard
![Dashboard](Dashboard1.png)

![Dashboard Overview](Dashboard2.png)

## AI Customer Conversations
![Conversations](conversation.png)

## Support Ticket Management
![Support Tickets](Ticket.png)

## Enterprise Knowledge Base
![Knowledge Base](KnowledgeBase.png)

![Knowledge Base Management](knowledgeBase2.png)

## Order and Return Management
![Orders and Returns](OrderAndReturn.png)
