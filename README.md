### Varun Darji

AI engineer at LetsTute, Mumbai. I build AI that shows its sources.

Most of my work is retrieval, agents and document extraction, and the rule I keep coming back to
is boring on purpose: a change stays only if it beats the baseline on a labelled set. If it
doesn't, it goes, however clever it felt at 2 a.m.

```text
~/varun $ cat now.txt
# updated December 2026
role      AI engineer, LetsTute
work      ERP document extraction, agent workflows, an image/video studio
reading   how to make LLM assistants cheaper without making them worse
hyperfocus  (rotates without notice) currently: eval sets that are too small to trust
```

**Things I built on my own, with the numbers they earned**

| | What it is | The bit I'm proud of |
|---|---|---|
| [StudyForge](https://github.com/Lukey-7/StudyForge) | Course notes in, a living textbook out, every paragraph cited | Six-layer hybrid retrieval took Recall@1 from 0.82 to 1.00 on 33 labelled queries; a judge model found 95% of paragraphs supported by their sources |
| [MARA](https://github.com/Lukey-7/mara) | Five agents (planner, researcher, summariser, critic, writer) answering over your documents | A note survives only if its quote appears verbatim in the source. Hybrid + rerank: Recall@5 0.857 → 0.929 over 317 chunks |
| [AxiomQuant](https://github.com/Lukey-7/AxiomQuant) | C++20 backtesting and portfolio engine | Built to tell me when a strategy *doesn't* work: in-sample Sharpe overstated ~2.7×, ~850 pp of survivorship bias, optimisers checked against cvxpy to 1e-8 |
| [ReconPilot](https://github.com/Lukey-7/ReconPilot) | Fund reconciliation and NAV checks, scored against planted breaks | Rules decide, the AI explains, a second person signs off. 190/200 planted breaks caught, every step in a hash-chained audit log |
| [FinTrack](https://github.com/Lukey-7/Personal_Finance_app) | Android app that turns bank and UPI SMS into an encrypted ledger | Runs entirely on the phone. No cloud, no account, no tracking |

Also lying around: an [inventory RL environment](https://github.com/Lukey-7/inventory-rl-env) where
PPO has to beat the classic (s, S) rule, and [a Tetris](https://github.com/Lukey-7/Lukey-tetris)
that I definitely did not build instead of sleeping.

**How I work, honestly**

I'm AuDHD. My process looks messy from the outside: six tabs, three half-finished branches, a
notes file nobody else could read. What comes out the other end is tested, written down and
measured, because I don't trust my own enthusiasm and I'd rather a number told me I was wrong
than a user did.

- Evaluation first. If I can't score it, I'm not done.
- Deterministic code for anything that touches money or figures; the model explains, it doesn't decide.
- I write the limitations section myself, before someone else finds them.

**Usually reaching for:** Python, FastAPI, LangGraph, PostgreSQL + pgvector, TypeScript, C++20, Docker.

**Find me:** [varun-darji.vercel.app](https://varun-darji.vercel.app/) · Discord `Luke_260`
