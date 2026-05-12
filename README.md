# Telnyx Inference Cookbooks

This repo contains hands-on cookbooks for building with Telnyx Inference. The examples are designed for developers who want to try Telnyx-hosted models quickly, understand the OpenAI-compatible API surface, and adapt working notebook patterns into real applications.

Telnyx Inference lets you call supported models through an OpenAI-compatible client by changing the API key and `base_url`, making it straightforward to test chat completions, prompting patterns, streaming, structured outputs, and other LLM workflows on Telnyx.

## Cookbooks

| Cookbook | What it covers | Open |
| --- | --- | --- |
| First Chat Completion with Telnyx Inference | Install the OpenAI SDK, add a Telnyx API key, create a Telnyx-backed OpenAI client, send a first chat completion request, and try your own prompt. | [GitHub](./Chat_completion_telnyx_inference.ipynb) · [Colab](https://colab.research.google.com/github/sonamg-droid/telnyx-inference/blob/main/Chat_completion_telnyx_inference.ipynb) |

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

Future cookbooks can build on the first chat completion flow with examples for streaming responses, structured JSON output, model comparison, retrieval workflows, and application-specific inference patterns.
