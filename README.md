# Telnyx Inference Cookbooks

This repo contains hands-on cookbooks for building with Telnyx Inference. The examples are designed for developers who want to try Telnyx-hosted models quickly, understand the OpenAI-compatible API surface, and adapt working notebook patterns into real applications.

Telnyx Inference lets you call supported models through an OpenAI-compatible client by changing the API key and `base_url`, making it straightforward to test chat completions, prompting patterns, streaming, structured outputs, and other LLM workflows on Telnyx.

## Cookbooks

| Cookbook | What it covers |
| --- | --- |
| [First Chat Completion with Telnyx Inference](./01_Chat_completion_telnyx_inference.ipynb) | Install the OpenAI SDK, add a Telnyx API key, create a Telnyx-backed OpenAI client, send a first chat completion request, and try your own prompt. |
| [Structured JSON Extraction with Telnyx Inference](./02_Structured_JSON_Extraction.ipynb) | Extract structured JSON from messy text such as support tickets, emails, leads, contracts, or incident reports using Telnyx Inference and an OpenAI-compatible client. |
| [RAG with Telnyx Inference](./03_RAG_Telnyx_Inference.ipynb) | Build a simple retrieval-augmented generation workflow: create a small knowledge base, generate embeddings, retrieve relevant documents, and answer questions with a Telnyx-hosted chat model grounded in retrieved context. |

## Getting Started

1. Open a cookbook in GitHub or Colab.
2. Add your Telnyx API key when prompted.
3. Run the cells from top to bottom.
4. Modify the prompt, model, or generation settings to test your own workflow.

## Requirements

- A Telnyx API key
- Python notebook environment such as Google Colab or Jupyter
- `openai` Python SDK

## What's Next

Future cookbooks can build on these flows with examples for streaming responses, model comparison, vector database integrations, and application-specific inference patterns.
