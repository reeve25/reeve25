# Reeve Masilamani

Software engineer, AI. I build LLM systems and prove they work: held-out evals, regression tests in CI, and traces from real use.
UC Davis B.S. Computer Science, new grad June 2027. Right now: agents, LLM evaluation and security tooling, and the infrastructure under them.

### What I build

- **Agents with evals.** BriefBot, a research agent for a university career center: 6 advisors produced 212 briefs in 5 weeks; accuracy on 60 held-out questions rose from 38% to 82%. (Private code.)
- **LLM security testing.** Fixes to [NVIDIA/garak](https://github.com/NVIDIA/garak), the LLM vulnerability scanner, and [civic-eval](https://github.com/reeve25/civic-eval), a prompt-injection, PII and citation suite for a government-services assistant.
- **The infrastructure under them.** [vulnprio](https://github.com/reeve25/vulnprio): FastAPI on AWS Lambda with Terraform, published as a GitHub Action.

### Upstream contributions

<!-- contributions-start -->
| Project | What | Status |
|---|---|---|
| [NVIDIA/garak](https://github.com/NVIDIA/garak), LLM vulnerability scanner | Fixed prompt-injection probes that sent 255 of 256 prompts with another prompt's generation settings; regression test. [#2260](https://github.com/NVIDIA/garak/pull/2260) | merged Oct 2026; credited in the [v0.17.1 release notes](https://github.com/NVIDIA/garak/releases/tag/v0.17.1) |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | Reported that a tripped output guardrail dropped sibling results that had already passed, with fix and tests. [#5743](https://github.com/openai/openai-agents-python/issues/5743) | co-authored the merged fix, [#6040](https://github.com/openai/openai-agents-python/pull/6040) (Nov 2026) |
| [Pydantic AI](https://github.com/pydantic/pydantic-ai) | Reported `TestModel` failing on list-form JSON-schema types, with fix. [#13089](https://github.com/pydantic/pydantic-ai/issues/13089) | co-authored the merged fix, [#13097](https://github.com/pydantic/pydantic-ai/pull/13097) (Nov 2026) |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | Cancelled computer, shell, custom and apply_patch tool calls left their trace span with no error. [#6535](https://github.com/openai/openai-agents-python/issues/6535) | co-authored the merged fix, [#6536](https://github.com/openai/openai-agents-python/pull/6536) (merged 2026-12-08) |
| [OpenAI Agents SDK](https://github.com/openai/openai-agents-python) | Misleading compaction warning after resuming a saved run. [#6533](https://github.com/openai/openai-agents-python/issues/6533) | reported; maintainers fixed the warning in [#6534](https://github.com/openai/openai-agents-python/pull/6534) (thanked); behaviour change declined |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | Report digest scored a detector that evaluated nothing as a total failure. [#2258](https://github.com/NVIDIA/garak/pull/2258) | open; awaiting maintainer review |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | `dan.MarkdownLink` could never fire on the image markdown its probe asks for. [#2450](https://github.com/NVIDIA/garak/pull/2450) | open; maintainers are discussing the approach |
| [microsoft/PyRIT](https://github.com/microsoft/PyRIT) | Windows E2E test server aborted on Node 24 to 26.13; root cause in Node's `Buffer.byteLength` fast path. [#5030](https://github.com/microsoft/PyRIT/pull/5030) | open; awaiting review |
| Reported, later fixed by maintainers | OpenAI Agents SDK [#5670](https://github.com/openai/openai-agents-python/issues/5670) (fixed in #6047); inspect_ai [#6438](https://github.com/UKGovernmentBEIS/inspect_ai/issues/6438) (#6771), [#6472](https://github.com/UKGovernmentBEIS/inspect_ai/issues/6472) (#6517) | reported |
| [inspect_ai](https://github.com/UKGovernmentBEIS/inspect_ai) | `TaskState.tools` setter empties the tool list when assigned from itself; fix branch ready. [#7169](https://github.com/UKGovernmentBEIS/inspect_ai/issues/7169) | reported; accepted by maintainers 2026-12-08, fix PR pending |
| [microsoft/PyRIT](https://github.com/microsoft/PyRIT) | `XXEOutputScorer` takes quadratic time on replies that repeat an entity, DOCTYPE or XInclude opener. [#5047](https://github.com/microsoft/PyRIT/issues/5047) | reported; assigned to reeve25, fix PR pending |
| [NeMo Guardrails](https://github.com/NVIDIA-NeMo/Guardrails) | Topic-safety rail passes input through when the judge model answers in a sentence. [#2687](https://github.com/NVIDIA-NeMo/Guardrails/issues/2687) | reported |
<!-- contributions-end -->

### Projects

| Project | What it does | Result |
|---|---|---|
| [vulnprio](https://github.com/reeve25/vulnprio) | Ranks container vulnerabilities by exploit likelihood (CISA KEV, EPSS, CVSS) | 883 High/Critical findings → 140 that need action across 4 public images; 61 tests; read p95 ≤ 121 ms in a 343-request AWS latency check. [Live demo](https://reeve25.github.io/vulnprio/) |
| [civic-eval](https://github.com/reeve25/civic-eval) | Eval harness for a government-services AI assistant: cited state-law facts, prompt injection, PII leakage, over-refusal | 63 scenarios, 3 models × 3 runs; 20 of 63 failed runs were scorer errors, not model errors |
| [FeelInk](https://github.com/reeve25/capital-hacks-5) | A tutor draws on a laptop; a blind student feels it as vibration on an Android phone and hears the labels | 3rd place, Health + Accessibility, Capital Hacks 5.0; tested end to end on a Pixel 8 |
| [FantasyFootball](https://github.com/reeve25/FantasyFootball) | XGBoost weekly projections | MAE 4.71 on 25,903 player-weeks, walk-forward validation; 235 tests |
| [ai-dev-setup](https://github.com/reeve25/ai-dev-setup) | How I run Claude Code and Codex with MCP on Windows | One config change cut the per-request prompt from 42.5k to 26.4k tokens (38%) |

<!-- Writing: uncomment each line only once its URL opens.
### Writing

- [How error analysis took BriefBot from 38% to 82% accuracy](https://reeve25.github.io/writing/briefbot-error-analysis/)
- [The harness bug that sent 255 of 256 garak prompts with the wrong settings](https://reeve25.github.io/writing/garak-harness-bug/)
- [Ranking 883 container CVEs down to the 140 that matter](https://reeve25.github.io/writing/vulnprio-883-to-140/)
-->

### How I use AI tools

I use Claude Code and Codex for most implementation. I review every diff, run the tests myself, keep the co-author trailers on, and say in PR descriptions what the AI did and what I checked.

### Contact

Reeve2500@gmail.com · [LinkedIn](https://www.linkedin.com/in/reeve-masilamani-606326222/) · [Site](https://reeve25.github.io)
