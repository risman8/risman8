# Hi, I'm Risman Nur Hakim 👋

**Independent security researcher & smart contract auditor in training** — Bogor, Indonesia.

I review DeFi protocol code for a living-in-progress: reading production Solidity, building invariant fuzz campaigns, and writing up what I find for bug bounty programs. I also build small, fast, heavily-tested programs — solvers, engines, and tools — usually under a deadline and a size limit.

## What I do

- **Smart contract security review** — manual code review of lending, oracle, and bridge logic
- **Invariant & property-based fuzzing** with Foundry (handler-based campaigns, ghost variables, deterministic coverage drivers)
- **Cross-chain bridge review** — message verification, relaying, and light-client seams
- **Oracle & liquidation accounting review** — price composition, accrual, share/debt accounting
- **Performance engineering in Python/TypeScript** — exact solvers and game engines, benchmarked and regression-tested

## Protocols I've reviewed

Independent research through public bug bounty programs and audit competitions. Protocol names only — findings stay with the programs until they choose to disclose.

**Across Protocol** · **UMA** · **Curvance** · **Polyester** · **Safe**

Recent work includes multi-surface deep reviews (managed optimistic oracle, dispute routing, escalation managers), liquidation-accounting and oracle-composition reviews on a Monad lending market, and fuzz campaigns of 500k+ handler calls per protocol.

## Selected builds

- **[checkers-entry](https://github.com/risman8/checkers-entry)** — Checkers engine in 4 KB of Python: alpha-beta search with a tempo bonus, built for a size-capped strength contest.
- **[nonogram-solver-entry](https://github.com/risman8/nonogram-solver-entry)** — Exact nonogram solver: line-DP propagation plus deterministic search (TypeScript, Node 22).
- **[btc-ledger-entry](https://github.com/risman8/btc-ledger-entry)** — DipBuy, a rule-based BTC ledger trading bot with a full decision journal (TypeScript).
- **[token-radar-entry](https://github.com/risman8/token-radar-entry)** — Token Launch Radar: ranks pre-token protocols by implied value with farm plans (TypeScript).
- **[space-exploration-entry](https://github.com/risman8/space-exploration-entry)** — Starfall Prospector, a complete 2D space exploration game in the browser (JavaScript).
- **[tiny-spreadsheet-entry](https://github.com/risman8/tiny-spreadsheet-entry)** — Tiny spreadsheet formula parser and evaluator (Node 22).
- **[news-image-entry](https://github.com/risman8/news-image-entry)** — Programmatic newspaper-style front page generated from world news (Python).

Also recently: a hybrid maze solver (monotone-path DP + bitset BFS + corridor compression) that solves a worst-case batch of 64 mazes at 120×120 in ~0.17s against a 0.75s limit, verified against 4,800 random mazes with zero mismatches.

## How I work

- Verify before claiming: every number above is measured, every solver is tested against an independent reference.
- Honest scope: if a surface is clean, I say it's clean. If something is out of my depth, I say that too.
- Write clearly: reports and READMEs that a tired reviewer can follow at 2 a.m.

## Contact

- GitHub: [@risman8](https://github.com/risman8)
- Email: [risman9009@gmail.com](mailto:risman9009@gmail.com)
- X: [@KimAllaska](https://x.com/KimAllaska)

*Open to security review work, audit assistance, and small well-scoped builds.*
