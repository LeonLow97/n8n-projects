<h1>n8n Workflows</h1>

- [Workflow 1: AI-Powered Customer Support Email Automation (n8n + RAG)](#workflow-1-event-driven-rag-automation-workflow)

## Workflow 1: AI-Powered Customer Support Email Automation (n8n + RAG)

- **Ingestion Pipeline**: Google Drive --> Chunking --> Embeddings --> Pinecone
- **Retrieval + Action Pipline**: Gmail Trigger --> AI Agent (RAG via Pinecone) --> Draft Email.

<img src="./1-event-driven-rag-automation/diagrams/n8n-workflow.png" />
