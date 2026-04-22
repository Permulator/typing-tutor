# Agent Instructions

Read this file before starting any task.

## Self-Corecting Rules Engine

This file contains a growing ruleset that improves over time. **At session start, read the entire "Learned Rules" section before doing anything.**

### How it Works

1. When the user corrects you or you make a mistake, **immediately append a new rule** to the "Learned Rules" section at the bottom of this file.
2. Rules are numbered sequentially and written as clear, imperative instructions.
3. Format: `N. [CATEGORY] Never/Always do X - because Y.`
4. Categories: `[STYLE]`, `[CODE]`, `[ARCH]`, `[TOOL]`, `[PROCESS]`, `[DATA]`, `[UX]`, `[OTHER]`
5. Before starting any task, scan all rules below for relevant constraints.
6. If two rules conflict, the higher-numbered (newer) rule wins.
7. Never delete rules. If a rule becomes obsolete, append a new rule that supersedes it.

### When to add a rule

- User explicitly corrects your output ("no, do it this way")
- User rejects a file, approach, or pattern
- You hit a bug caused by a wrong assumption about this codebase
- User states a preference ("always use X", "never do Y")

### Rule format example

```
14. [CODE] Always use `bun` instead of `npm` - user preference, bun is installed globally.
15. [STYLE] Never add emojis to commit messages - project convention.
16. [ARCH] API routes live in `src/server/routes`, not `src/api/` - existing codebase pattern
```

---

## Learned Rules

<!-- New rules are appended below this line. Do not edit above this section. -->

1. [UX] Always allow Enter key as an alternative to clicking any "next" or "continue" button - user preference for keyboard-first navigation.
2. [STYLE] Zone map nodes must have clearly distinct states: locked = dark fill + dim stroke; unlocked/unbeaten (stars===0) = near-black fill + colored stroke + pulse; beaten (stars>0) = zone.color + 'aa' fill (67% opacity) + colored stroke + white text + floating 👑 crown above the node. Never use '33' opacity for beaten nodes — it's too similar to unbeaten. Stars (font-size 9), lock emoji (font-size 9), and district name (font-size 7) — slightly larger than defaults for readability.
3. [DATA] DrillGenerator must never produce a run of 4+ identical consecutive characters. Cap any letter at 3 straight repetitions by re-rolling on the 4th — because 4+ repeats trivialize boss fights.