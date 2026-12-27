# Aditya Chauhan

Systems, small models & autonomous software. Independent mechanistic ML research at [research.adityac.tech](https://research.adityac.tech).

[@dragonofllms](https://x.com/dragonofllms) · [research.adityac.tech](https://research.adityac.tech) · [adityac.tech](https://adityac.tech) · [LinkedIn](https://www.linkedin.com/in/adityamc/)

## Mechanistic ML Research

**[adityac.research](https://research.adityac.tech)** — 5 studies (109 runs, 115K–1.59M parameters) on mechanistic interpretability, test-time compute, and tiny world models, trained on one Apple M5 with MLX. Every study ships as an interactive write-up, LaTeX paper/PDF, and full run logs.

- **[Exp #1](https://research.adityac.tech/exp-01/)** — *Circuit fragility vs. reuse under fine-tuning shift*: offset shifts keep Fourier circuits intact (cos 0.997); 10% label corruption memorizes noise while keeping 74.3%–74.9% clean accuracy regardless of weight decay.
- **[Exp #2](https://research.adityac.tech/exp-02/)** — *Depth by recurrence vs. depth by parameters*: weight-tied looped transformer climbs from 45.1% to 85.6% OOD on 2× deeper pointer chains via test-time loops.
- **[Exp #3](https://research.adityac.tech/exp-03/)** — *Causal circuit surgery*: blind Fourier filtering repairs label-noise damage in a grokked transformer from 74.7% to 99.2% clean accuracy.
- **[Exp #4](https://research.adityac.tech/exp-04/)** — *Memory is not robustness*: under mid-episode physics shocks on cart-pole, a stateless MLP (100% survival) beats recurrent world-model controllers.
- **[Exp #5](https://research.adityac.tech/exp-05/)** — *Silent latent backtracking*: a 507K-parameter looped transformer searches 9×9 Sudoku inside its hidden state without emitting tokens (53.0% on T3-brutal at L = 256).

## Selected work

**[luce-cli](https://github.com/adityachauhan0/luce-cli)** · Rust
A library, reading room, and writing desk in your terminal. Opens EPUB, PDF, Kindle, local-OCR scans, and web articles; ships 1,557 free Standard Ebooks classics offline; exposes every action as a scriptable JSON CLI and Lua/JS plugin API.

**[explore-index](https://github.com/adityachauhan0/explore-index)** · Agent Skill
Stops AI coding agents from re-exploring an already-mapped codebase. Cut provider-billed token usage by **39.9%** across 31 live runs (p = 0.0005) with zero accuracy loss.

**[DragonTail](https://github.com/adityachauhan0/DragonTail)** · macOS
See and control every machine on your tailnet from one Mac app. [dragontail.site](https://dragontail.site)

**[deckdown](https://github.com/adityachauhan0/deckdown)** · JavaScript
A Markdown presentation engine for AI agents. Decks render locally to PDF, PNG, and PPTX with no hosted service in the loop.

**[Yuzu](https://github.com/adityachauhan0/yuzu)** · Swift
A local AI agent for macOS running on-device through [uzu](https://github.com/trymirai/uzu). Connects to Slack, GitHub, Notion, and any MCP server, learning workflows from skill files. [Site](https://adityachauhan0.github.io/yuzu)

**[Laya](https://github.com/adityachauhan0/laya-computer-use)** · Python
A computer-use MCP for macOS. Accessibility builds the action table, an MLX model picks one, and the host types it after you approve.

## Before that

Systems work from scratch: a [64-bit Rust microkernel](https://github.com/adityachauhan0/rust_os), a [stack VM and language](https://github.com/adityachauhan0/hyle) with its own garbage collector, and a [BitTorrent client](https://github.com/adityachauhan0/go-torrent) in Go. Also founder of Ceyral Tech ([Growia CRM](https://growiacrm.com)).
