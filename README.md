# Juan Benjumea

**LL.M. fiddling with LLMs.**

I’m a Brussels-based legal and technology professional. I turn legal and administrative rules into software, data workflows and AI-supported processes — currently tax automation and process modernization in the public sector. I work in English, Dutch, French, Spanish and German.

## Selected work

- **[qlix](https://github.com/huaxel/qlix):** Git-native inspection and editing for Qlik Sense apps, with offline checks and reviewable change plans. Published on PyPI as [`qlix`](https://pypi.org/project/qlix/); try it offline with `uvx qlix init demo`. Python, YAML, Qlik Engine API.
- **[Tenderpad](https://tenderpad.juanbenjumea.me/) (demo):** matches Belgian public tenders with small companies, shows the evidence behind each match and flags where a company may not qualify. A person makes the final call. Rust, DuckDB, MCP; built for my Applied Computer Science thesis.
- **[agentq](https://github.com/huaxel/agentq):** a capacity-aware dispatcher for coding agents. It picks a model per task from subscription quota, cost and capability, and runs it in an isolated worktree with logs and checks. Also reachable over MCP. JavaScript, SQLite.
- **[Spanish housing, checked](https://github.com/huaxel/spanish-housing-data-analysis):** a reproducible study of Spanish house prices against built stock and household growth, 2001 to 2025. Every input is pinned, published housing claims are quoted verbatim and recomputed, and negative results stay in. Python, DuckDB, Evidence; [live explorer](https://vivienda.juanbenjumea.me/).
- **[JuegosMineros](https://www.juegosmineros.app/):** a public fantasy football application with around 200 players. I build and operate the full stack: live drafts, data ingestion and production monitoring. TypeScript, SvelteKit, Cloudflare Workers, D1.

## Pi tooling

Extensions and libraries I publish on npm under `@juanbenjumea`:

- **[pi-agy](https://github.com/huaxel/pi-agy):** connects the [Pi](https://pi.dev) coding agent to Google’s Antigravity CLI — live model catalog, session continuity, quota awareness, background tasks and an approval-gated MCP tool bridge. CI and a protocol-replay test suite.
- **[pi-vibe-acp](https://github.com/huaxel/pi-vibe-acp):** Mistral Vibe for Pi over the Agent Client Protocol — native provider and delegation tool, with live model discovery from the installed binary.
- **Smaller extensions:** [pi-dynamic-footer](https://github.com/huaxel/pi-dynamic-footer) (status footer and quota bars), [pi-todos](https://github.com/huaxel/pi-todos), [pi-go-on](https://github.com/huaxel/pi-go-on), [pi-worksheet-loop](https://github.com/huaxel/pi-worksheet-loop).
- **Supporting libraries:** [pi-provider-usage-fetcher](https://github.com/huaxel/pi-provider-usage-fetcher) (shared subscription-usage fetchers) and [pi-agent-runtime](https://github.com/huaxel/pi-agent-runtime) (subprocess and ACP client primitives for Pi agent adapters).

[Website and CV](https://juanbenjumea.me/) · [Blog](https://juanbenjumea.me/blog/) · [X](https://x.com/huaxel_) · [LinkedIn](https://www.linkedin.com/in/juan-benjumea-moreno/) · [Email](mailto:mail@juanbenjumea.me)
