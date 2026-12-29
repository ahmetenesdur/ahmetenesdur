<!-- markdownlint-disable MD013 MD033 MD041 -->

<div align="center">
<img src="https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExaGJ1dDRjdGlpMnNhOGgwOWVjdGVibm90NWdqOG5laDdqZm9qc2I3eCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/de2Bd0zXO07EIxwLj8/giphy.gif" alt="Developer banner" width="100%" />
<h1 align="center">Welcome, I'm Enes</h1>
<h3 align="center">Full-Stack Software Engineer</h3>
<p align="center">Product Engineering · Applied AI · System Design</p>
</div>

### About

I build products end to end, mostly in DeFi: trading apps, wallet integrations, indexers, smart contracts, mobile apps and MCP servers for AI agents.
At [Fibrous Finance](https://www.fibrous.finance), a multi-chain DEX aggregator on Starknet, Base, HyperEVM and Monad ($400M+ volume, 880K+ users), I built and maintain the trading app and created FibX and Fiberscope.

### Selected work

| Project | What it is |
| --- | --- |
| [Fibrous trading app](https://app.fibrous.finance) | Swaps, batch swaps and an AI command palette in 11 languages, with 1,700+ tests. I wrote 102 of its 109 merged PRs. |
| [FibX](https://www.fibrous.finance/fibx) | Fibrous's CLI and MCP server for AI agents on Base, HyperEVM and Monad. Per-transaction and daily spending limits; listed in the Official MCP Registry; 9K+ npm downloads. |
| [Fiberscope](https://fiberscope.org) | Analytics for CoW Protocol solvers on Base, BNB Chain, Ethereum and Robinhood Chain. Its Base figures match CoW's own Dune dashboard. |
| [StarkFi](https://starkfi.app) | Starknet DeFi toolkit: CLI, 52-tool MCP server, agent skills and a Telegram bot. [Week 1 winner](https://x.com/starkfiapp/status/2042561196201525752), Starkzap Developer Bounty Challenge V2. |
| [Frenlock](https://frenlock.fun) | Co-founder. A Solana devnet vault where friends hold the brake on your big memecoin withdrawals: Rust/Anchor program and Expo iOS/Android app; the app is on the Solana dApp Store. Honorable mention, CertiK track at Colosseum's Crypto World's Fair. |
| [Esasen](https://esasen.com.tr) | Sole engineer. A live Turkish digital newspaper with a 38-tool MCP server for its newsroom. |
| [Detent](https://detent.fit) | Watch-first strength logger in SwiftUI, live on the App Store. |
| [whodo](https://github.com/ahmetenesdur/whodo) | A Rust terminal dashboard that shows what your AI coding agents are doing and which one needs you. macOS and Linux, on Homebrew. |
| [LocAI](https://github.com/ahmetenesdur/locai) | AI localization CLI with 6 LLM providers. 2K+ npm downloads. |
| [Vercel → Cloudflare skill](https://github.com/ahmetenesdur/nextjs-vercel-to-cloudflare-skill) | Agent Skill covering 31 traps from two production Next.js migrations to Cloudflare Workers. |

### Open source

Seven bug fixes merged in six Web3 projects since December 2026:

| Project | What was wrong |
| --- | --- |
| [viem #5966](https://github.com/wevm/viem/pull/5966) (co-author) | `getLogs` and `getContractEvents` dropped matching logs when an event had an unnamed input. |
| [viem #6003](https://github.com/wevm/viem/pull/6003) (co-author) | With multicall batching on, `getBalance` threw at blocks before the Multicall3 deployment. |
| [Solana Kit #2305](https://github.com/anza-xyz/kit/pull/2305) | `fixEncoderSize` left old bytes in a field when it wrote a shorter value. |
| [starknet.js #1838](https://github.com/starknet-foundation/starknet.js/pull/1838) | `CallData` and `Contract` threw on some Cairo 2 ABIs with a constructor without inputs. |
| [rindexer #550](https://github.com/joshstevens19/rindexer/pull/550) | No-code indexing panicked on events with struct parameters. |
| [LiteSVM #497](https://github.com/LiteSVM/litesvm/pull/497) | Error enums in the Node.js package had no members at run time. |
| [python-hdwallet #162](https://github.com/hdwallet-io/python-hdwallet/pull/162) | Dogecoin and Namecoin private keys were exported with the wrong network prefix. |

I work on these with AI agents. Chainpatch, my private workflow for it, reproduces a defect before any fix and has a second model review the patch; I read the diff and run the tests before I submit.

Earlier: the [Starkzap SDK](https://github.com/keep-starknet-strange/starkzap/pulls?q=is%3Apr+author%3Aahmetenesdur) (gasToken option, ESM fix) and [Handy](https://github.com/cjpais/Handy/pull/582) (Turkish localization).

### Stack

TypeScript, Python, React, Next.js, Node.js, Tailwind CSS, React Native, Solidity, Viem, Wagmi, Ethers.js, Rust, PostgreSQL, Docker, AWS, Cloudflare Workers, MCP, LLM APIs and Vercel AI SDK.

**Agentic coding:** Claude Code and Codex with spec-driven plans, subagents and agent skills; Sentry, PostHog and Neon connected over MCP.
