# Project 1: AI-Powered Customer Support Email Automation (n8n + RAG)

## Overview

This project automates customer support email replies for a retail bank using n8n and
a Retrieval-Augmented Generation (RAG) AI agent. The workflow retrieves authoritative
product information from bank factsheets and generates draft email responses for
human review, reducing response time and AI hallucination risk.

## Problem Statement

Customer Service Officers (CSOs) manually search PDF product factsheets and draft
emails, leading to:
- Long response times
- Inconsistent answers
- Risk of incorrect information

## Solution Architecture

<img src="./diagrams/n8n-workflow.png" />

- n8n for workflow orchestration
- Gmail Trigger for incoming customer emails
- RAG pipeline using Pinecone Vector Store
- OpenAI LLM for answer generation
- Human-in-the-loop via Gmail draft review

### Document Ingestion Workflow

This workflow ingests bank product factsheets into a vector database for retrieval.

Steps:
1. Google Drive Trigger detects uploaded PDFs
2. PDFs are loaded and split into chunks
3. Chunks are converted into embeddings
4. Embeddings are stored in Pinecone

### Email Response Workflow

1. Gmail Trigger detects a new customer email
2. Email content is passed to an AI Agent
3. Relevant product information is retrieved from Pinecone
4. LLM generates a response using a fixed CSO email template
5. A Gmail draft is created for human review

## AI Safety & Hallucination Mitigation

- Retrieval-Augmented Generation (RAG) using bank-approved factsheets
- System prompt enforces retrieval usage
- **Syetem Message**: AI instructed to decline if information is not found
- Human-in-the-loop via draft email review

# Gmail Workflow

## Draft Email

<img src="./diagrams/gmail-workflow-draft-email.png" />

## AI Agent

<img src="./diagrams/gmail-workflow-ai-agent.png" />

## AI Agent System Message

<img src="./diagrams/gmail-workflow-system-message.png" />

# Performance & Time Savings

- Manual process: ~15 minutes per email
- Automated workflow: ~1–2 minutes
- Time saved: ~13–14 minutes per email

# Limitations

- Requires up-to-date product factsheets in Pinecone
- Gmail Trigger polling introduces up to 1-minute delay
- AI responses still require human approval
