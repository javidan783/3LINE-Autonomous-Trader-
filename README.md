# 3LINE Autonomous Trader — Master Documentation Package

**Document baseline:** v2 package, reconciled with owner-approved decisions and clarifications through 2026-12-05.  
**Package revision:** v4 — consolidated architecture and isolated-build baseline.  
**Status:** Architecture baseline for repository construction and isolated implementation; not a claim that the software is already complete or production-ready.

## Purpose
This package consolidates the previous documentation baseline with the decisions made in the subsequent project discussions. It is the controlling specification for building a clean, isolated 3LINE release, preserving the currently running VPS/Bale deployment until the replacement has passed acceptance and the owner authorizes cutover.

## Frozen decisions
- Bale main menu has exactly four entries: **ماشین صرافی‌ساز**, **ماشین استراتژی‌ساز**, **تحلیل و بهینه‌سازی**, **ماشین اجرای معاملات**. The independent manager-builder button is removed; manager duties are part of execution management.
- Execution modes are **Manual** and **Automatic** only. Manual is signal/notification only and submits no orders. Automatic requires explicit owner enablement and all authorization, connection, risk and environment gates.
- The three reference-timeframe managers have 5m / 15m / 60m reference TFs, lower/higher supporting TFs, and 14% / 28% / 56% allocation. Reserve is 2%.
- There are nine dedicated manager banks (three managers × Spot/Futures/Arbitrage). The required term is **بانک اختصاصی مدیر تایم‌فریم مرجع**.
- Strategy Builder alone creates strategy IDs, versions and bank registrations. Optimizer never writes to a bank, creates IDs or submits orders.
- Strategy sources include Pine Script, MetaTrader 5/MQL5, other supported languages/platforms, public/open-source GitHub repositories and the owner's private project repository.
- Backup destinations are private GitHub, personal Google Drive, the iPhone application backup area and encrypted iPhone local storage. No password, token, API key, private key or app session secret is included in any backup.
- A new release is built and tested in a clean isolated environment. The existing VPS and Bale bot remain intact until explicit owner-approved cutover.
- No Live trading without explicit owner authorization after demo acceptance.

## Read this package in order
1. `PROJECT_CHARTER.md` and `NON_NEGOTIABLE_RULES.md`
2. `DECISION_REGISTER.md` and `CONVERSATION_DECISIONS_AND_V2_RECONCILIATION.md`
3. `ARCHITECTURE.md`, `MODULE_CONTRACTS.md`, `FUNCTIONAL_SPECIFICATION.md`
4. Manager, strategy ingestion, backtest, optimizer, scanner, risk and execution specifications
5. Bale UI, mobile application, security, backup/recovery and migration specifications
6. `CURRENT_STATE_BASELINE.md`, `OPEN_ITEMS_AND_BLOCKERS.md`, test plan and traceability matrix

## Baseline and change control
The v2 ZIP is retained as the historical baseline, not treated as the final authority where it conflicts with later owner-approved decisions. This v4 package records those reconciliations. Any future change to a frozen decision requires a dated owner instruction and a new decision-register entry. Do not infer approval from an implementation suggestion.

## Important status distinction
“Specified” does not mean “implemented”; “build passes” does not mean “accepted”; “backtest passes” does not authorize live trading. Every implementation item requires tests and evidence. Unresolved numerical thresholds and source-of-truth details remain explicitly open in `OPEN_ITEMS_AND_BLOCKERS.md`.

## Deployment boundary
This package does not authorize modifying the currently running VPS, deleting files, replacing the Bale service, connecting live exchange APIs or enabling automatic/live trading. First create and validate the new repository and isolated deployment. See `MIGRATION_PLAN.md`.
