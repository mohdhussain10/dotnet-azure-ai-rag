# RAG Document Chat API

A .NET 10 backend that lets users upload documents and ask questions about them. Answers come only from the user's own files and include source citations.

The ingestion and retrieval pipeline is written directly in C#, without Azure AI Search indexers or a RAG framework.

> This is the backend repository. The React UI is in progress in a separate repository.


## Features

- Background document processing with a transactional outbox and RabbitMQ
- Hybrid search (keyword + vector) in Azure AI Search
- Answers with source citations and short-term conversation memory
- Search results filtered by user, so users only get answers from their own documents
- Duplicate file detection using SHA-256
- JWT authentication with Supabase Auth

## Tech stack

| Area | Technology |
|---|---|
| API | .NET 10, ASP.NET Core Web API, FluentValidation |
| Database | PostgreSQL (Supabase), Entity Framework Core 10 |
| Authentication | Supabase Auth, JWT Bearer (JWKS, ES256/RS256) |
| Storage | Azure Blob Storage |
| Search | Azure AI Search (BM25 + HNSW vector search) |
| AI | Google Gemini (`gemini-embedding-001`, `gemini-2.5-flash-lite`) |
| Messaging | RabbitMQ |
| PDF parsing | PdfPig |
| DevOps | Docker, Docker Compose, GitHub Actions, GHCR |

## Architecture

### Document ingestion

```mermaid
flowchart LR
    A[Upload API] --> B[(Blob Storage)]
    A --> C[(PostgreSQL<br/>document + outbox event)]
    C --> D[Outbox publisher]
    D --> E[[RabbitMQ]]
    E --> F[Processing consumer]
    B --> F
    F --> G[Gemini embeddings]
    G --> H[(Azure AI Search)]
```

1. The API validates the file (type and 25 MB limit), checks for duplicates and uploads it to Blob Storage.
2. The document record and outbox event are saved in one database transaction. The API then returns with status `Pending`.
3. `OutboxPublisherService` polls the outbox every 3 seconds and publishes events to RabbitMQ.
4. `FileProcessingConsumerService` extracts the text, splits it into 1,000-character chunks with a 200-character overlap, creates embeddings and indexes them.
5. The document is marked `Completed` or `Failed`.

### Chat and retrieval

```mermaid
flowchart LR
    A[Question] --> B[Gemini embedding]
    B --> C[Hybrid search<br/>filtered by user]
    C --> D[Top 4 chunks<br/>+ last 6 messages]
    D --> E[Gemini chat]
    E --> F[Answer + citations]
```

The system prompt tells the model to answer only from the retrieved text and to say so when there isn't enough information.

## Design decisions

- **Background processing:** Parsing and embedding originally ran inside the upload request, which made uploads slow and dependent on external services. They now run in the background.
- **Transactional outbox:** The document and its event are saved together, so an upload is not lost if RabbitMQ is unavailable.
- **`FOR UPDATE SKIP LOCKED`:** Several API instances can read the outbox without picking up the same rows at the same time.
- **Idempotent consumer:** Documents already marked `Completed` are skipped if a message is delivered twice.
- **Hybrid search:** Keyword search finds exact terms such as names and codes, while vector search finds text with a similar meaning.

## Project structure

```
RAG.API             Controllers, services, background workers, validators, DTOs
RAG.Domain          Entities
RAG.Infrastructure  DbContext, EF Core configurations, migrations
```

## API endpoints

All endpoints except authentication require a Bearer token.

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/Authentication/signup` | Create an account |
| POST | `/api/Authentication/Login` | Sign in and get a token |
| POST | `/api/FileUpload/Upload` | Upload a document |
| GET | `/api/FileUpload/GetAll` | List uploaded documents |
| POST | `/api/FileUpload/Remove/{documentId}` | Remove a document |
| POST | `/api/Chat` | Ask a question |
| GET | `/api/Chat/conversations` | List conversations |
| GET | `/api/Chat/conversations/{conversationId}` | Get message history |
| DELETE | `/api/Chat/conversations/{conversationId}` | Delete a conversation |

Example chat request (use `null` as the `conversationId` to start a new conversation):

```json
{
  "conversationId": null,
  "message": "What is the notice period in this contract?"
}
```

## Getting started

### Prerequisites

- .NET 10 SDK
- Docker
- Supabase project
- Azure Storage account with a blob container
- Azure AI Search service
- Google Gemini API key

### Configuration

No keys are included in this repository. Add your own using user secrets, environment variables or `appsettings.Development.json`:

```json
{
  "ConnectionStrings": {
    "SupabasePostgres": "Host=...;Port=5432;Database=postgres;Username=postgres;Password=...;SSL Mode=Require;Trust Server Certificate=true;"
  },
  "Supabase": {
    "Url": "https://YOUR_PROJECT_REF.supabase.co",
    "Key": "YOUR_ANON_KEY",
    "JwtSecret": "YOUR_SUPABASE_JWT_SECRET"
  },
  "AzureStorage": {
    "BlobStorageConnectionString": "YOUR_CONNECTION_STRING",
    "BlobContainer": "YOUR_CONTAINER_NAME"
  },
  "AzureAISearch": {
    "Endpoint": "https://YOUR_SEARCH_SERVICE.search.windows.net",
    "ApiKey": "YOUR_SEARCH_ADMIN_KEY",
    "IndexName": "rag-documents-index"
  },
  "Gemini": {
    "ApiKey": "YOUR_GEMINI_API_KEY",
    "EmbeddingDeploymentName": "gemini-embedding-001",
    "ChatModel": "gemini-2.5-flash-lite"
  },
  "RabbitMQ": {
    "HostName": "localhost",
    "Port": 5672,
    "UserName": "guest",
    "Password": "guest",
    "ExchangeName": "rag.events.exchange",
    "RoutingKey": "file.uploaded",
    "QueueName": "rag.file.processing.queue"
  }
}
```

### Apply database migrations

```bash
dotnet ef database update --project RAG.Infrastructure --startup-project RAG.API
```

### Run with the .NET CLI

```bash
docker compose up -d rabbitmq
dotnet run --project RAG.API
```

Swagger is available at `http://localhost:5169/swagger` in Development mode.

### Run with Docker Compose

Set the values from `docker-compose.yml` in a `.env` file, then run:

```bash
docker compose up --build
```

The API runs on port `8080` and the RabbitMQ dashboard on port `15672`.

## CI/CD

GitHub Actions runs on the `develop` branch:

- **Pull request:** restore, build and test
- **Merge:** build the Docker image and push it to GitHub Container Registry

## Known limitations

- Removing a document does not yet delete its chunks from Azure AI Search.
- `.docx` files pass validation, but text extraction is not supported yet.

## Roadmap

- Retries and a dead-letter queue for failed messages
- Document processing status endpoint
- Unit and integration tests

## Author

**Mohd Hussain Rizvi**: [LinkedIn](https://www.linkedin.com/in/erhussainrizvi/) | [GitHub](https://github.com/mohdhussain10)