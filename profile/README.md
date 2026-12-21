# QuartzUnit

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/QuartzUnit/.github/blob/main/LICENSE)

**LLM-native tools for data collection, extraction, and agent safety.**

We build lightweight, composable Python libraries designed for AI agents and local LLMs. Every tool ships with a CLI, Python API, and MCP server — no cloud dependencies required.

## Ecosystem

```
Collect          Extract          Search           Monitor          Guard
─────────        ─────────        ─────────        ─────────        ─────────
feedkit    ───→  markgrab   ───→  embgrep    ───→  diffgrab         agent-action-policy
(RSS/Atom)       (HTML/PDF/       (semantic)       (web change      agent-loop-guard
                  YouTube)                          tracking)       llm-degen-guard
                 docpick
                 (OCR→JSON)       browsegrab ───→  snapgrab
                                  (browser         (screenshot)
                                   agent)
```

## Libraries

| Package | Description | PyPI | Tests |
|---------|-------------|------|-------|
| [markgrab](https://github.com/QuartzUnit/markgrab) | URL → LLM-ready markdown (HTML, YouTube, PDF, DOCX) | [![PyPI](https://img.shields.io/pypi/v/markgrab)](https://pypi.org/project/markgrab/) | 114 |
| [docpick](https://github.com/QuartzUnit/docpick) | Schema-driven document OCR → structured JSON | [![PyPI](https://img.shields.io/pypi/v/docpick)](https://pypi.org/project/docpick/) | 217 |
| [feedkit](https://github.com/QuartzUnit/feedkit) | RSS/Atom collection with 444 curated feeds | [![PyPI](https://img.shields.io/pypi/v/feedkit)](https://pypi.org/project/feedkit/) | 34 |
| [browsegrab](https://github.com/QuartzUnit/browsegrab) | Token-efficient browser agent for local LLMs | [![PyPI](https://img.shields.io/pypi/v/browsegrab)](https://pypi.org/project/browsegrab/) | 200 |
| [snapgrab](https://github.com/QuartzUnit/snapgrab) | URL → screenshot + metadata, VLM vision-model optimized | [![PyPI](https://img.shields.io/pypi/v/snapgrab)](https://pypi.org/project/snapgrab/) | 29 |
| [diffgrab](https://github.com/QuartzUnit/diffgrab) | Web page change tracking with structured diffs | [![PyPI](https://img.shields.io/pypi/v/diffgrab)](https://pypi.org/project/diffgrab/) | 89 |
| [embgrep](https://github.com/QuartzUnit/embgrep) | Local semantic search — embedding-powered grep | [![PyPI](https://img.shields.io/pypi/v/embgrep)](https://pypi.org/project/embgrep/) | 74 |
| [llm-degen-guard](https://github.com/QuartzUnit/llm-degen-guard) | LLM output degeneration detector (4-signal scoring) | [![PyPI](https://img.shields.io/pypi/v/llm-degen-guard)](https://pypi.org/project/llm-degen-guard/) | 55 |
| [agent-loop-guard](https://github.com/QuartzUnit/agent-loop-guard) | Agent infinite loop detection (sliding window) | [![PyPI](https://img.shields.io/pypi/v/agent-loop-guard)](https://pypi.org/project/agent-loop-guard/) | 78 |
| [agent-action-policy](https://github.com/QuartzUnit/agent-action-policy) | Declarative action policies for AI agents | [![PyPI](https://img.shields.io/pypi/v/agent-action-policy)](https://pypi.org/project/agent-action-policy/) | 69 |

**Total: 959 tests across 10 packages**

## Showcase

End-to-end examples showing how QuartzUnit packages chain together:

| Project | Pipeline | What it does |
|---------|----------|-------------|
| [newswatch](https://github.com/QuartzUnit/newswatch) | feedkit → markgrab → embgrep → diffgrab | RSS news monitoring with semantic search and change tracking |
| [watchdeck](https://github.com/QuartzUnit/watchdeck) | diffgrab → markgrab → snapgrab → guard trio | Web page monitoring with visual diffs and safety guards |

## Design Principles

- **Local-first** — No API keys, no cloud. Runs on CPU or your own GPU.
- **Composable** — Each tool does one thing well. Chain them via Python or MCP.
- **MCP native** — Every package includes an MCP server for LLM agent integration.
- **Zero/minimal deps** — Guard libraries have zero dependencies. Extraction tools use only essential libs.

## License

All QuartzUnit repositories are licensed under [MITNC-1.0](https://github.com/QuartzUnit/.github/blob/main/LICENSE) (MIT + No Claude).
