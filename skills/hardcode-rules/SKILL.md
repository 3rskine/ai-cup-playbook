---
name: hardcode-rules
description: Turn a process rule into a code check with failing tests and a registry entry, so agents cannot skip it. Use when the user says /hardcode, when an agent repeats the same process mistake, or when a rule exists only in documentation.
---

# hardcode-rules

A rule that lives only in documentation will be broken again. A rule is done only when it has all three: a check in code, a test that fails, and a registry entry.

Origin: AICUP 2026 Go, where 79 rules were enforced this way. The same competition also showed the cost: late in the competition every launch passed through so many gates that they slowed work down. Before adding a rule, confirm the mistake it blocks has actually happened.

## Step 1: Make it decidable

| Field | Content |
|---|---|
| Trigger | When the rule applies |
| Check | A condition code can decide with a number or a string |
| On failure | Reject, mark invalid, or stop and ask for a fix |

Remove words that cannot be decided, such as "appropriate" or "enough".

## Step 2: Pick one checkpoint

| Checkpoint | Fits |
|---|---|
| CI | ticket fields, docs matching code, data paths |
| Dispatch entry | worker count, model, effort, brief fields |
| Job launch | resource plan, GPU identity, inputs present, no backprop on CPU |
| Agent pre-tool hook | reading forbidden data, dangerous commands |

Do not edit hooks, CI workflows or permission settings yourself. List the needed change and let the user decide.

## Step 3: Check and tests

1. Write the check as a pure function: explicit input, returns a list of problems.
2. Write at least one failing case and one passing case per rule. Name tests `test_<rule>_<mistake>`.

## Step 4: Register

Add a row: rule, checkpoint, status (wired into CI, or library only), test names. Generate the human-readable table from the registry. A test must confirm the registry, the table and the tests agree.

## Never

- loosen a check to make a test pass
- check only that text exists without checking its content
