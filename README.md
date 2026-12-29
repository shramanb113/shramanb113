# Shraman Banerjee

I build storage, search and agent infrastructure, mostly in Go and Rust.

Third-year Mechanical Engineering student at Jadavpur University (2024–28), Kolkata. I taught myself backend and systems engineering by building search and storage from scratch.

**Looking for:** backend, distributed-systems and AI-infrastructure internships, and remote roles.

[LinkedIn](https://linkedin.com/in/shramanb113) · [X](https://x.com/shramanb113) · [Email](mailto:shramanbanerjee9@gmail.com)

## Projects

### [ZENITH](https://github.com/shramanb113/ZENITH): search for AI agents that runs inside your app

No server and no API key: a library in your process and a file on your disk. Packages for [npm](https://www.npmjs.com/package/zenith-search), Python and Go, plus an MCP server.

- **Durability:** writes go to a write-ahead log first, and crash tests replay every possible power-cut point.
- **Measured:** splitting long files into passages raised Recall@10 on a code-search test set from 0.20 to 0.41 (193 queries). [Method and results](https://github.com/shramanb113/ZENITH/blob/main/design/EVAL.md).
- **Honest about misses:** the evaluation also records where it fails, including questions the documents cannot answer.

### [ZeroCache](https://github.com/shramanb113/ZeroCache): embedding cache for RAG ingestion

Written in Rust, with pluggable providers, so repeated ingestion does not pay to embed the same text twice.

## Merged open-source work

| Project | Change |
|---|---|
| [mastra-ai/mastra](https://github.com/mastra-ai/mastra) | [`mastra build` refuses to empty a running dev server's directory](https://github.com/mastra-ai/mastra/pull/22405) |
| | [Enforce the body size limit on DELETE requests](https://github.com/mastra-ai/mastra/pull/20015) |
| [lmnr-ai/lmnr](https://github.com/lmnr-ai/lmnr) | [Stop a request body from overriding the authorised project](https://github.com/lmnr-ai/lmnr/pull/2253) |
| [pythonnative/pythonnative](https://github.com/pythonnative/pythonnative) | [Add `--json` output to `pn doctor`](https://github.com/pythonnative/pythonnative/pull/76) |
| [wybthon/wybthon](https://github.com/wybthon/wybthon) | [Element helpers](https://github.com/wybthon/wybthon/pull/17), [form tests](https://github.com/wybthon/wybthon/pull/27), [issue and PR templates](https://github.com/wybthon/wybthon/pull/28), [move tooling to uv](https://github.com/wybthon/wybthon/pull/29) |

**Open for review:** [KubeElasti](https://github.com/KubeElasti/KubeElasti/pulls?q=is%3Apr+author%3Ashramanb113), [internetarchive/Zeno](https://github.com/internetarchive/Zeno/pulls?q=is%3Apr+author%3Ashramanb113), [supabase-go](https://github.com/supabase-community/supabase-go/pull/51)

## Tools I use

Go · Rust · TypeScript · Java · PostgreSQL · gRPC · Docker · Kubernetes · Linux

## Also

- Finalist, IEEE JUSB DoubleSlash Hackathon (750+ participants)
- Core member, JU ACM Student Chapter (AI and Blockchain division)

<!-- GITHUBWALLPAPER:START -->
<picture>
<source media="(prefers-color-scheme: dark)" srcset="https://pub-98d2cd4dac4e4a9d899b190ba95f3ace.r2.dev/cards/36h2ikvsxq6dlcjyyx1jw5no-dark.svg?v=1786435036083">
<source media="(prefers-color-scheme: light)" srcset="https://pub-98d2cd4dac4e4a9d899b190ba95f3ace.r2.dev/cards/36h2ikvsxq6dlcjyyx1jw5no-light.svg?v=1786435036083">
<img alt="GitHub profile card" src="https://pub-98d2cd4dac4e4a9d899b190ba95f3ace.r2.dev/cards/36h2ikvsxq6dlcjyyx1jw5no-dark.svg?v=1786435036083">
</picture>
<p align="right"><sub><a href="https://githubwallpaper.com">made with githubwallpaper.com</a></sub></p>
<!-- GITHUBWALLPAPER:END -->
