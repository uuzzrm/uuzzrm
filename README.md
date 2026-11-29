<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/profile-banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/profile-banner-light.svg" />
  <img src="assets/profile-banner-light.svg" alt="Ruiming Zhao — AI agents and developer tools" width="100%" />
</picture>

I build AI agents and developer tools. My focus is what happens after the first successful run: checking the output, tracing failures, and making the work repeatable.

### Featured project

<table width="100%">
  <tr>
    <td valign="top" width="100%">
      <sub>BUILDING AT PRYSAI LAB</sub><br />
      <strong><a href="https://github.com/Prysai/Prysai-LLM-Playbook">Prysai LLM Playbook</a></strong><br />
      An open curriculum for writing clear requests and checking model output.<br />
      <a href="https://docs.prysai.com/llm-playbook/">Start the guided foundation route</a>
    </td>
  </tr>
</table>

### Selected upstream work

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <sub>TEST RELIABILITY</sub><br />
      <strong><a href="https://github.com/jupyterlab/jupyter-chat/pull/521">Jupyter Chat</a></strong><br />
      Made chat updates synchronous and <a href="https://github.com/jupyterlab/jupyter-chat/pull/486">avoided SQLite lock contention</a> in parallel UI tests.
    </td>
    <td width="50%" valign="top">
      <sub>AGENT RUNTIME</sub><br />
      <strong><a href="https://github.com/a5c-ai/babysitter/pull/1727">Babysitter</a></strong><br />
      Reused the active session run without changing explicit run behavior.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <sub>RUN LOGS</sub><br />
      <strong><a href="https://github.com/oomol-lab/open-connector/pull/342">Open Connector</a></strong><br />
      Extended credential redaction to more URL forms.
    </td>
    <td width="50%" valign="top">
      <sub>PARSER CORRECTNESS</sub><br />
      <strong><a href="https://github.com/squid-protocol/gitgalaxy/pull/1764">GitGalaxy</a></strong><br />
      Fixed <code>#else</code> handling when a preprocessor condition is unknown.
    </td>
  </tr>
</table>

<details>
<summary>Open the full contribution record</summary>

- [jupyterlab/jupyter-chat](https://github.com/jupyterlab/jupyter-chat) · [PR #521](https://github.com/jupyterlab/jupyter-chat/pull/521) · [#486](https://github.com/jupyterlab/jupyter-chat/pull/486)\
  Eliminated SQLite YStore lock contention in parallel UI tests, then made internal chat ID and timestamp mutations synchronous while retaining observer delivery without background-task leakage.

- **microsoft/agent-framework** · historical record (upstream links currently unavailable)\
  Made rejected MCP skill archives visible at the operational warning level, preserved Mistral prompt-cache usage details, clarified supported skill-script arguments, and forwarded GitHub Copilot telemetry configuration to its CLI client.

- [gnt-ai/gnt](https://github.com/gnt-ai/gnt) · [PR #183](https://github.com/gnt-ai/gnt/pull/183) · [#182](https://github.com/gnt-ai/gnt/pull/182) · [#178](https://github.com/gnt-ai/gnt/pull/178) · [#177](https://github.com/gnt-ai/gnt/pull/177) · [#176](https://github.com/gnt-ai/gnt/pull/176) · [#175](https://github.com/gnt-ai/gnt/pull/175) · [#174](https://github.com/gnt-ai/gnt/pull/174) · [#173](https://github.com/gnt-ai/gnt/pull/173) · [#172](https://github.com/gnt-ai/gnt/pull/172) · [#168](https://github.com/gnt-ai/gnt/pull/168) · [#164](https://github.com/gnt-ai/gnt/pull/164) · [#163](https://github.com/gnt-ai/gnt/pull/163) · [#162](https://github.com/gnt-ai/gnt/pull/162) · [#138](https://github.com/gnt-ai/gnt/pull/138)\
  Expanded CLI automation with JSON output and connector coverage; added guarded Cline and OpenAI Agents SDK integrations; and strengthened terminal formatting, repository conventions, documentation, and review output.

- [vllm-project/semantic-router](https://github.com/vllm-project/semantic-router) · [PR #2907](https://github.com/vllm-project/semantic-router/pull/2907) · [#2896](https://github.com/vllm-project/semantic-router/pull/2896) · [#2874](https://github.com/vllm-project/semantic-router/pull/2874)\
  Corrected Router Replay attribution, wired configured Milvus consistency through cache reads and collection setup, and removed a racy Dashboard assertion while retaining stable lifecycle guarantees.

- [livekit/agents](https://github.com/livekit/agents) · [PR #6866](https://github.com/livekit/agents/pull/6866) · [#6810](https://github.com/livekit/agents/pull/6810)\
  Added explicit Google Speech-to-Text project selection while preserving credential-based discovery, and corrected the final sentence span so tokenization includes the input's last character.

- [oomol-lab/open-connector](https://github.com/oomol-lab/open-connector) · [PR #342](https://github.com/oomol-lab/open-connector/pull/342) · [#332](https://github.com/oomol-lab/open-connector/pull/332) · [#300](https://github.com/oomol-lab/open-connector/pull/300)\
  Expanded the Resend connector from basic sending into batch, scheduling, retrieval, cancellation, and attachment workflows; made run-log summaries resilient to malformed values; and redacted credentials in protocol-relative and non-HTTP URLs.

- [pipecat-ai/pipecat](https://github.com/pipecat-ai/pipecat) · [PR #5298](https://github.com/pipecat-ai/pipecat/pull/5298)\
  Made AssemblyAI speech recognition inherit the pipeline input sample rate unless callers provide an explicit override.

- [thangldw/ragops](https://github.com/thangldw/ragops) · [PR #30](https://github.com/thangldw/ragops/pull/30)\
  Added an offline Phoenix recorded-score adapter with deterministic case-ID joins, synthetic fixtures, documentation, and tests.

- [ag2ai/ag2](https://github.com/ag2ai/ag2) · [PR #3160](https://github.com/ag2ai/ag2/pull/3160) · [#3148](https://github.com/ag2ai/ag2/pull/3148)\
  Added HEIC and HEIF MIME types to the Gemini image-input path, and made persistent sub-agent delegation reuse one stream instance so its turn lock actually serializes concurrent work.

- [mlflow/mlflow](https://github.com/mlflow/mlflow) · [PR #25010](https://github.com/mlflow/mlflow/pull/25010) · [#25000](https://github.com/mlflow/mlflow/pull/25000)\
  Preserved provider-specific usage metadata across Gemini, Anthropic, and OpenAI-compatible gateway adapters, with regression coverage for normalized and nested usage details.

- [jupyterlab/jupyter-ai](https://github.com/jupyterlab/jupyter-ai) · [PR #1639](https://github.com/jupyterlab/jupyter-ai/pull/1639)\
  Added a concise interaction model explaining how chat, personas, ACP agents, model providers, and MCP tools fit together.

- [MSKazemi/kubeintellect](https://github.com/MSKazemi/kubeintellect) · [PR #116](https://github.com/MSKazemi/kubeintellect/pull/116) · [#111](https://github.com/MSKazemi/kubeintellect/pull/111) · [#105](https://github.com/MSKazemi/kubeintellect/pull/105)\
  Made the memory-recall similarity floor configurable, updated the <code>kube-q</code> Homebrew formula, and documented v4 data-handling boundaries.

- [squid-protocol/gitgalaxy](https://github.com/squid-protocol/gitgalaxy) · [PR #1764](https://github.com/squid-protocol/gitgalaxy/pull/1764) · [#1761](https://github.com/squid-protocol/gitgalaxy/pull/1761) · [#1760](https://github.com/squid-protocol/gitgalaxy/pull/1760) · [#1724](https://github.com/squid-protocol/gitgalaxy/pull/1724) · [#1710](https://github.com/squid-protocol/gitgalaxy/pull/1710) · [#1657](https://github.com/squid-protocol/gitgalaxy/pull/1657) · [#1655](https://github.com/squid-protocol/gitgalaxy/pull/1655) · [#1654](https://github.com/squid-protocol/gitgalaxy/pull/1654) · [#1639](https://github.com/squid-protocol/gitgalaxy/pull/1639) · [#1201](https://github.com/squid-protocol/gitgalaxy/pull/1201)\
  Improved detector correctness across TypeScript, C#, C++, and Go: recovered missed bodyless functions, retained unknown macro branches, eliminated phantom matches, recognized <code>readonly</code>/<code>ref</code> structs, and prevented silent archetype-metric dimension truncation.

- [mastra-ai/mastra](https://github.com/mastra-ai/mastra) · [PR #21559](https://github.com/mastra-ai/mastra/pull/21559) · [#21281](https://github.com/mastra-ai/mastra/pull/21281) · [#21147](https://github.com/mastra-ai/mastra/pull/21147)\
  Kept array text-streams valid for batched first chunks, resolved dynamic models once per assigned-tool batch, and fixed CommonJS schema compatibility by bundling the Zod conversion dependencies.

- [felladrin/MiniSearch](https://github.com/felladrin/MiniSearch) · [PR #2390](https://github.com/felladrin/MiniSearch/pull/2390) · [#2387](https://github.com/felladrin/MiniSearch/pull/2387) · [#2386](https://github.com/felladrin/MiniSearch/pull/2386) · [#2385](https://github.com/felladrin/MiniSearch/pull/2385) · [#2377](https://github.com/felladrin/MiniSearch/pull/2377) · [#2375](https://github.com/felladrin/MiniSearch/pull/2375) · [#2372](https://github.com/felladrin/MiniSearch/pull/2372) · [#2370](https://github.com/felladrin/MiniSearch/pull/2370) · [#2367](https://github.com/felladrin/MiniSearch/pull/2367) · [#2339](https://github.com/felladrin/MiniSearch/pull/2339) · [#2324](https://github.com/felladrin/MiniSearch/pull/2324)\
  Reworked the search experience with a proper landing page, clearer result hierarchy, and reduced-motion-aware drawers; hardened it end-to-end for IME and non-Latin follow-ups, failure states, early rate limiting, SSRF-safe capped thumbnail fetches, and robust error handling.

- [a5c-ai/babysitter](https://github.com/a5c-ai/babysitter) · [PR #1727](https://github.com/a5c-ai/babysitter/pull/1727)\
  Made process-backed run creation safely adopt the active session-start bare run while retaining explicit-run and cross-boundary create-new safeguards.

- [nullcache/corecoder-ts](https://github.com/nullcache/corecoder-ts) · [PR #7](https://github.com/nullcache/corecoder-ts/pull/7) · [#6](https://github.com/nullcache/corecoder-ts/pull/6) · [#5](https://github.com/nullcache/corecoder-ts/pull/5) · [#3](https://github.com/nullcache/corecoder-ts/pull/3) · [#2](https://github.com/nullcache/corecoder-ts/pull/2) · [#1](https://github.com/nullcache/corecoder-ts/pull/1)\
  Hardened agent execution around cancellation, retry aborts, SSE and tool-input edge cases, request timeouts, context calibration, and CLI contracts; also documented installation, providers, tools, and runtime controls.

- [wshobson/agents](https://github.com/wshobson/agents) · [PR #662](https://github.com/wshobson/agents/pull/662)\
  Made plugin evaluation preserve and resolve nested skill references relative to the current skill, preventing valid helpers from being incorrectly penalized.

- [seva9523/EvalRepro](https://github.com/seva9523/EvalRepro) · [PR #12](https://github.com/seva9523/EvalRepro/pull/12)\
  Added <code>--no-id_preview</code> to suppress sample ID previews while preserving sample and field digests.

- [abenneto/gandharva](https://github.com/abenneto/gandharva) · [PR #19](https://github.com/abenneto/gandharva/pull/19)\
  Refined README formatting and section headers.

</details>

<!--
Maintenance format for future entries:
1. Confirm the upstream pull request has a non-empty merged_at value.
2. Group multiple merged PRs under the same upstream project.
3. Link each merged PR while the upstream URL is public; label an unavailable upstream record.
Only add an entry after the upstream PR is actually merged.
-->

### Background

My background is in network operations and independent development. My work also includes retrieval and evaluation, MCP, and training and fine-tuning image models.

[Prysai Lab](https://github.com/Prysai) / [Studio website](https://prysai.com/) / [Hugging Face](https://huggingface.co/uuzzrm)

<details>
<summary>Upstream projects I follow</summary>

These are projects I study or contribute to, not projects I own.

- [RAGOps](https://github.com/thangldw/ragops) — offline evaluation and release gates.
- [PydanticAI](https://github.com/pydantic/pydantic-ai) — typed tools and structured outputs.
- [FastMCP](https://github.com/PrefectHQ/fastmcp) — MCP servers and clients.
- [Promptfoo](https://github.com/promptfoo/promptfoo) — evaluation and red teaming.
- [Browser Use](https://github.com/browser-use/browser-use) — browser control for agents.
- [Spec Kitty](https://github.com/Priivacy-ai/spec-kitty) — specification-driven development.

</details>

<details>
<summary>Account star history</summary>

Historical snapshots of total stars across tracked public repositories, not the star count of any single project.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/uuzzrm/uuzzrm/main/assets/account-stars-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/uuzzrm/uuzzrm/main/assets/account-stars-light.svg" />
    <img src="https://raw.githubusercontent.com/uuzzrm/uuzzrm/main/assets/account-stars-light.svg" alt="uuzzrm account repository star history" width="100%" />
  </picture>
</p>

[Data and snapshot dates](data/account-stars.json) · [Collection workflow](https://github.com/uuzzrm/uuzzrm/actions/workflows/update-account-stars.yml)

</details>
