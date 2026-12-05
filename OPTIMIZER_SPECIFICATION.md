# Self-Optimizer Specification

## Authority boundary
Optimizer evaluates and recommends parameter candidates. It cannot submit/cancel orders, alter open positions, change risk limits, or rewrite strategy logic.

## Trigger
Run only on explicit owner request or an approved schedule. Do not launch heavyweight optimization after every closed trade. Keep the last valid approved configuration active until a replacement passes validation and approval.

## Algorithms
### Machine Learning
A genuine ML workflow must identify features/labels, train/validation split, model family, fit procedure, metrics, calibration/overfit controls, artifact serialization and inference. A random/grid search must not be labelled ML.

### Genetic Algorithm
A genuine GA must implement population initialization, fitness evaluation, selection, crossover, mutation, elitism policy, stopping criteria, random seed and run provenance. A simple parameter sweep must not be labelled GA.

## Objectives
Consider profitability, win rate, drawdown, profit factor, stability across periods, OOS results and sample size. Numerical weights, hard thresholds and tie-breakers are OPEN until owner approval; do not invent them.

## Three-timeframe condition
All three manager-specific TFs must have valid aligned data for a complete optimization run. If any required TF is missing, incomplete or invalid, mark run incomplete and do not promote a candidate.

## Promotion lifecycle
CREATED → TRAINED → VALIDATED → OOS_PASSED → REVIEW_REQUIRED → APPROVED → ACTIVE or REJECTED.
Activation creates a new immutable version and changes active pointer atomically. Previous version remains recoverable.

## Self-repair
Allowed: recover from transient technical errors, reject malformed parameter values, restore last known valid candidate.
Not allowed without owner approval: changing formula, signal semantics, manager identity, allocation, risk policy or execution behavior.
