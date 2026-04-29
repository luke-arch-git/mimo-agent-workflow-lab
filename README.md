# MiMo Agent Workflow Lab

Personal AI agent workflows for daily intelligence, content production, and study review.

中文说明见 [README.zh-CN.md](README.zh-CN.md).

This repository collects the three agent workflows currently being used and iterated:

1. AI information screening and daily briefing
2. Content topic mining for Xiaohongshu, WeChat articles, and private communities
3. Obsidian-based study review and exam progress management

The goal is to test how a Chinese-first model such as Xiaomi MiMo can handle long-context
analysis, multi-agent task decomposition, evidence-based summarization, and repeated
automation loops in real personal productivity scenarios.

## Why This Requests The Highest Available Token Plan

These workflows are token-heavy by design:

- They process many public sources, screenshots, logs, and notes in one run.
- They use multiple agent passes instead of one-shot generation.
- They require Chinese summarization, fact checking, ranking, rewriting, and review.
- They are intended to run every day, not as a one-off demo.

Planned MiMo evaluation focus:

- Chinese long-text comprehension and synthesis
- Stable instruction following across multi-step agent chains
- Cost-effective high-volume summarization
- Agent orchestration for personal knowledge and content workflows
- Code and documentation assistance for an Obsidian study dashboard

The project has two usage tiers:

- Baseline personal workflows: about 31.5M tokens/month.
- Max-quota evaluation plan: about 10.9B tokens/month, or 32.8B tokens over a 90-day evaluation cycle.

The high-quota plan is reserved for parallel MiMo evaluations: multi-topic daily briefings,
batch content generation, Obsidian study-corpus analysis, agent regression suites, and
long-context stress tests. The purpose is to use the highest available quota responsibly
for reproducible Chinese agent evaluation, not to inflate claimed historical usage.

## Workflows

### 1. Daily Intelligence Agent

Collects public information from AI, crypto, technology products, and education sources.
Then it removes duplicates, scores each item, verifies claims, and generates a Chinese
daily briefing that can be reused in a knowledge base, newsletter, or community post.

Pipeline:

```mermaid
flowchart LR
    A["Public sources"] --> B["Collect"]
    B --> C["Deduplicate"]
    C --> D["Score importance"]
    D --> E["Fact-check claims"]
    E --> F["Chinese briefing"]
    F --> G["Obsidian / WeChat / Community"]
```

### 2. Content Topic Agent

Turns raw information into topic cards, article outlines, titles, hooks, short posts, and
publishing material. Different model roles handle source extraction, angle selection,
title optimization, and final rewriting.

### 3. Obsidian Study Review Agent

Supports a learning dashboard for exam preparation. It helps record study time, blind
spots, review status, and daily progress, then produces structured feedback and development
tasks for an Obsidian plugin.

## Quick Start

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -e .
python -m mimo_agent_workflow_lab.cli examples/sources.json
python -m unittest discover -s tests
```

The default runner uses a local deterministic model client so reviewers can run the
project without API keys.

To connect an OpenAI-compatible endpoint later:

```bash
export MIMO_API_BASE="https://your-mimo-compatible-endpoint"
export MIMO_API_KEY="..."
export MIMO_MODEL="mimo-model-name"
```

No API key or private data is committed to this repository.

## Repository Structure

```text
src/mimo_agent_workflow_lab/
  agents.py          # agent roles and deterministic local fallbacks
  cli.py             # runnable demo
  llm_client.py      # pluggable model client interface
  pipelines.py       # daily briefing, content, and study workflows
  schemas.py         # typed data models
  token_budget.py    # token demand estimation
examples/
  sources.json       # sample source items
docs/
  architecture.md    # design and data flow
  token-plan.md      # projected token usage
  reviewer-notes.md  # what evaluators should inspect
tests/
  test_pipelines.py
```

## Current Status

- Local runnable demo: ready
- Multi-agent workflow skeleton: ready
- Token budget model: ready, with baseline and max-quota tiers
- MiMo/OpenAI-compatible client adapter: ready for endpoint configuration
- Production source connectors: intentionally excluded from the public demo because they
  may contain private account data or platform-specific credentials

## Evaluation Plan

If granted MiMo token quota, the next iteration will:

1. Run multi-topic Chinese information screening for at least 90 consecutive days.
2. Compare MiMo output with Claude, Gemini, GPT, DeepSeek, and other models on Chinese
   summarization quality, hallucination rate, and rewrite usefulness.
3. Use MiMo in batch content, study-review, long-context, and agent regression loops where
   repeated revision and high throughput are required.
4. Publish non-sensitive benchmark notes and practical findings back into this repository.

## License

MIT
