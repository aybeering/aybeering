**English** | [简体中文](./README.zh-CN.md)

## Hi, I'm aybeering

I spend most of my time on two separate things: **prediction market making** (both the strategies and the systems that run them) and **proactive AI agents**.

What ties them together for me is pretty simple—I like building things that hold up in messy real-world conditions, not just clean backtests or shiny demos.

### Current Focus

#### 1. Prediction Market Making
Prediction market order books are thin, event-driven, and unforgiving of naive assumptions—most strategies that look good on paper break down once queue priority, adverse selection, and live state drift enter the picture. I research quoting and pricing strategies alongside the execution and replay infrastructure behind them, so edge is genuinely measurable before capital is at risk and live systems stay deterministic under real market stress.

I built [makerReplay](https://github.com/aybeering/makerReplay), an open-source tool that estimates how much of a trade at my price would reach my resting orders. In the [11-share example](https://github.com/aybeering/makerReplay#run-the-11-share-example), the same trade appears on both outcome books. The replay counts it once, allocating four shares to orders ahead of mine, five to my first order, and two to my second.

#### 2. Proactive Agent Infrastructure
Most AI agents today are passive: they wait for a prompt, lack awareness of what you're actually working on, and either interrupt too often or act without reliable verification. I'm working on perception and runtime primitives that let agents quietly understand workspace context, judge *when* to take initiative, and verify their actions safely.

### How I Build

I write most of my code with AI. Models are great at typing fast, so I focus on the parts they still need a human for—deciding what to build, keeping the structure clean, and making sure the codebase doesn't quietly turn into AI slop.

### Interests

Drawn to **uncertainty**, **normal distributions**, and **periodic functions**.

### Reach Out

Open to conversations on prediction markets, proactive agents, or anything around probability and software.

- **Website**: [ayb.best](https://ayb.best)
- **X**: [@aybeering](https://x.com/aybeering)
- **Email**: [zeeyoungyio@gmail.com](mailto:zeeyoungyio@gmail.com)
- **GitHub**: [@aybeering](https://github.com/aybeering)
