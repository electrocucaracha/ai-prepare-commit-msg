---
title: How-to guides
nav_order: 2
has_children: true
---

Goal-oriented recipes for common tasks with `ai-prepare-commit-msg`.
Install the Git hook for hook-based workflows;
for manual Vim use without a hook,
configure the shortcut in [How to install](how-to-install.md)
and follow the Vim usage guide.

| Guide                                                           | Use when you need to…                                |
| --------------------------------------------------------------- | ---------------------------------------------------- |
| [How to install](how-to-install.md)                             | Add the hook to a repository                         |
| [How to uninstall](how-to-uninstall.md)                         | Remove the hook from a repository                    |
| [Choose commit types with a decision model](decision-models.md) | Select a Conventional Commit type with Jev or Ollaya |
| [Add a custom LLM provider](custom-providers.md)                | Route model calls through your own backend           |
| [Use an Ollama server on another machine](remote-ollama.md)     | Generate messages with a remote Ollama model         |
| [Track usage and AI savings](telemetry.md)                      | Export telemetry and interpret usage and savings     |
| [Use Vim without a Git hook](vim-integration.md)                | Generate a message from a Vim commit buffer          |
