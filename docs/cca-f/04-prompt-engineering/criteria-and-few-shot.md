# Criteria & Few-Shot Prompting

> Domain: **Prompt Engineering & Structured Output (20%)** · Tasks 4.1–4.2  
> Theme: **explicit categories + targeted examples beat vague conservatism.**

## Explicit criteria > vague conservatism (Task 4.1)

| Weak | Strong |
|---|---|
| “Be conservative / only high-confidence” | “Flag comments **only when claimed behavior contradicts actual code**” |
| “Report important issues” | Categorical: report bugs & security; **skip** minor style / local idioms |
| Vague severity labels | Severity levels with **concrete code examples** each |

### Trust and false positives

High FP categories destroy trust in **accurate** categories. Exam-aligned move: temporarily **disable** noisy categories while you improve their prompts — don’t keep shipping noise.

### Worked bug: noisy review bot

Devs ignore the bot because style nits drown auth bugs.  
**First move:** explicit report/skip categories (+ examples); optionally disable the worst FP category.  
**Not first:** “be more confident,” sentiment filters, or more style few-shots.

## Few-shot: highest leverage for consistency (Task 4.2)

Use **2–4 targeted examples** when detailed instructions alone still produce inconsistent format or judgment.

| Few-shot purpose | Example |
|---|---|
| Ambiguous tool/action choice | Show why `lookup_order` beat `get_customer` for “order #123” |
| Desired output shape | location · issue · severity · suggested fix |
| False-positive reduction | Acceptable pattern vs genuine bug |
| Extraction variety | Inline citations vs bibliography; tables vs narrative |
| Escalation calibration | When to escalate vs resolve |

Few-shot teaches **generalization** to novel patterns — not just rote matching of listed cases.

### Escalation calibration (prompting fix)

When the agent escalates easy cases and keeps hard policy-exception cases:

→ Add **explicit escalation criteria + few-shot demos**.

Unreliable proxies (often wrong answers): self-reported confidence, sentiment analysis, heavy ML classifiers **before** prompt work.

## Decision rules

| Problem | Prefer |
|---|---|
| Inconsistent finding format | Few-shot format demos |
| Borderline false positives | Few-shots of acceptable vs real issues |
| Vague “be careful” reviews | Categorical criteria + severity examples |
| Extraction misses weird layouts | Few-shots across document structures |
| Bad escalate/resolve mix | Criteria + few-shot (not confidence score) |

## Build checklist

1. Rewrite a vague review prompt into categorical criteria with ≥1 example per severity.
2. Add 2–4 few-shots for ambiguous cases; measure format consistency.
3. Disable one high-FP category; confirm trust/signal improves.
4. Escalation few-shots: easy resolve vs policy-gap escalate vs “human now.”
5. Extraction few-shots for two wildly different doc layouts.

## Exam traps

- “Be conservative” as the precision fix.  
- Confidence thresholds as the first escalation fix.  
- Sentiment as complexity proxy.  
- Jumping to a separate classifier before prompt criteria/few-shot.  
- Few-shots that only show perfect cases (no ambiguity).

## Exam signals

- Noisy PR bot → categorical criteria / disable bad categories.  
- Inconsistent format → few-shot shape demos.  
- “Most effective first step” for escalation → criteria + few-shot.
