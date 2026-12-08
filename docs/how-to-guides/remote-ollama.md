---
title: Use an Ollama server on another machine
parent: How-to guides
nav_order: 5
---

# Use an Ollama server on another machine

Use this guide when the Ollama server runs on a different host
than the one where you commit.

## Steps

1. On the Ollama host, listen on the network interface.
   By default Ollama only binds to `127.0.0.1`.

   ```bash
   OLLAMA_HOST=0.0.0.0:11434 ollama serve
   ```

   Restrict access with a firewall or a VPN,
   because Ollama has no built-in authentication.

2. Pull the model on the Ollama host:

   ```bash
   ollama pull llama3.1
   ```

3. On your machine, point LiteLLM to the server
   with `OLLAMA_API_BASE`
   and select the model with the `ollama_chat/` prefix:

   ```bash
   export OLLAMA_API_BASE=http://ollama-host.example:11434
   export LITELLM_PROXY_MODEL=ollama_chat/llama3.1
   ```

4. Verify the connection:

   ```bash
   curl "$OLLAMA_API_BASE/api/tags"
   git add -p
   prepare-commit --model "$LITELLM_PROXY_MODEL"
   ```

## Behavior details

- `OLLAMA_API_BASE` is read by LiteLLM;
  `LITELLM_PROXY_API_BASE` is only used for the `litellm_proxy/` provider.
- Prefer `ollama_chat/` over `ollama/`.
  It uses the `/api/chat` endpoint, which applies the model's chat template.
- Ollama needs no API key.
  If a reverse proxy requires one,
  pass headers with `LITELLM_EXTRA_HEADERS_JSON`.
- Increase `LITELLM_REQUEST_TIMEOUT` for large models,
  because the first request may load the model into memory.
- Headroom counts tokens locally and never downloads tokenizers.
  For Llama-family, Qwen, DeepSeek, and similar models
  it would need the optional `transformers` package,
  which is not installed.
  Headroom logs `Compression failed ... No module named 'transformers'`
  and the prompt is sent uncompressed.
  This warning is harmless.

## Related

- [Configuration reference](../references/configuration.md)
