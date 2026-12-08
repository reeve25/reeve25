# Reeve Masilamani

Software engineer, AI. I build LLM systems and prove they work: held-out evals, regression tests in CI, and traces from real use.
UC Davis B.S. Computer Science, new grad June 2027. Right now: agents, LLM evaluation and security tooling, and the infrastructure under them.

### What I build

- **Agents with evals.** BriefBot, a research agent for a university career center: 6 advisors produced 212 briefs in 5 weeks; accuracy on 60 held-out questions rose from 38% to 82%. (Private code.)
- **LLM security testing.** Fixes to [NVIDIA/garak](https://github.com/NVIDIA/garak), the LLM vulnerability scanner, and [civic-eval](https://github.com/reeve25/civic-eval), a prompt-injection, PII and citation suite for a government-services assistant.
- **The infrastructure under them.** [vulnprio](https://github.com/reeve25/vulnprio): FastAPI on AWS Lambda with Terraform, published as a GitHub Action.

### Upstream contributions

<!-- contributions-start -->
| Project | What it fixed | Status |
|---|---|---|
| [NVIDIA/garak](https://github.com/NVIDIA/garak), LLM vulnerability scanner | Three prompt-injection probes sent 255 of 256 prompts with another prompt's generation settings; fix with regression tests. [#2260](https://github.com/NVIDIA/garak/pull/2260), issue [#2259](https://github.com/NVIDIA/garak/issues/2259) | merged 2026-10-08 |
| [openai/openai-agents-python](https://github.com/openai/openai-agents-python), OpenAI Agents SDK | Reported with repro and fix branch: a tripped output guardrail dropped the results of sibling guardrails that had already passed. Issue [#5743](https://github.com/openai/openai-agents-python/issues/5743) | fixed upstream in [#6040](https://github.com/openai/openai-agents-python/pull/6040), 2026-11-16 |
| [openai/openai-agents-python](https://github.com/openai/openai-agents-python) | Reported with repro and fix branch: Conversations session history came back with `async_` instead of the `async` wire field, so replayed history sent an unknown parameter. Issue [#5670](https://github.com/openai/openai-agents-python/issues/5670) | fixed upstream in [#6047](https://github.com/openai/openai-agents-python/pull/6047), 2026-11-16 |
| [pydantic/pydantic-ai](https://github.com/pydantic/pydantic-ai) | Reported with repro and fix branch: `TestModel` crashed on tool schemas whose `type` is a list such as `["string", "null"]` (MCP and AG-UI tools). Issue [#13089](https://github.com/pydantic/pydantic-ai/issues/13089) | fixed upstream in [#13097](https://github.com/pydantic/pydantic-ai/pull/13097), 2026-11-16 |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | The report digest scored a detector that evaluated nothing as a total failure; skip the eval record instead. [#2258](https://github.com/NVIDIA/garak/pull/2258), issue [#2251](https://github.com/NVIDIA/garak/issues/2251) | open |
| [NVIDIA/garak](https://github.com/NVIDIA/garak) | The `dan.MarkdownLink` detector could never fire on the markdown images its probe asks for; regex fix with tests. [#2450](https://github.com/NVIDIA/garak/pull/2450) | open, reviewed |
| [NVIDIA-NeMo/Guardrails](https://github.com/NVIDIA-NeMo/Guardrails), NeMo Guardrails | The topic-safety rail let off-topic input through when the judge model answered in a sentence; fix with tests ready. Issue [#2687](https://github.com/NVIDIA-NeMo/Guardrails/issues/2687) | open |

Full list: [upstream PRs](https://github.com/search?q=is%3Apr+author%3Areeve25+-user%3Areeve25&type=pullrequests) · [upstream issues](https://github.com/search?q=is%3Aissue+author%3Areeve25+-user%3Areeve25&type=issues)
<!-- contributions-end -->

### Projects

| Project | What it does | Result |
|---|---|---|
| [vulnprio](https://github.com/reeve25/vulnprio) | Ranks container vulnerabilities by exploit likelihood (CISA KEV, EPSS, CVSS); GitHub Action that comments ranked findings on PRs | 883 High/Critical findings → 140 that need action across 4 public images; 61 tests; read p95 ≤ 121 ms in a 343-request AWS latency check. [Live demo](https://reeve25.github.io/vulnprio/) |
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
