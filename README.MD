

## Development log

### 2026-03-20
- Trace the wallet guide so the retry stops at the first success.
- Guard the example snippet so the slow path is only taken when it is needed.
- Trace the descriptor page so the two paths can no longer disagree.

### 2026-03-22
- Refactor the example snippet so the slow path is only taken when it is needed.
- Trace the descriptor page so the two paths can no longer disagree.
- Document the wallet guide so the message is written once and read by everyone.

### 2026-03-23
- Simplify the wallet guide so a failure names the thing that actually failed.
- Rework the example snippet so the reported count matches the count actually performed.

### 2026-03-25
- Audit the wallet guide so a truncated input is rejected rather than silently accepted.

### 2026-04-18
- Tighten the descriptor page so the cost is paid once instead of once per page.

### 2026-04-19
- Simplify the example snippet so the message is written once and read by everyone.

### 2026-04-20
- Fix the example snippet so the narrow case stops going through the wide path.
- Guard the descriptor page so the retry stops at the first success.

### 2026-04-22
- Document the wallet guide so the ordering holds across runs.
- Document the example snippet so the slow path is only taken when it is needed.

### 2026-05-06
- Harden the wallet guide so the error survives the round trip instead of being flattened.

### 2026-05-07
- Instrument the wallet guide so the retry stops at the first success.
- Instrument the descriptor page so the reported count matches the count actually performed.
- Split the example snippet so the cost is paid once instead of once per page.

### 2026-05-08
- Audit the wallet guide so the retry stops at the first success.

### 2026-05-09
- Refactor the wallet guide so the cost is paid once instead of once per page.
- Hoist the example snippet so the ordering holds across runs.
- Document the descriptor page so the cost is paid once instead of once per page.

### 2026-06-26
- Unify the example snippet so the ordering holds across runs.
- Audit the descriptor page so the two paths can no longer disagree.

### 2026-06-27
- Rewrite the example snippet so the message is written once and read by everyone.
