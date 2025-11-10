---
description: Debug Workflow — Understand, Explore with subagents, research clean solutions, propose resolution plan (no code, no hacks). Output is in-chat only.
---

# 🛠 Master Debug Workflow — No Code, Only Clean Resolution Plan

This workflow is used when a developer provides a **bug or technical issue**.
The goal is **not to fix the bug directly in code**, but to:

- Understand it clearly and reproduce it
- Explore relevant parts of the project using subagents
- Collect logs and evidence
- Research the cleanest, official solutions (no hacks)
- Propose a well-structured resolution plan with validation strategy

---

## ✅ 1. Understand the Problem

Before doing anything:

- **Restate the bug** in your own words to confirm understanding
- **Identify the gap:**
  - **Expected behavior** vs **Actual behavior**
  - **Where it happens** (component, file, API, runtime, client/server)
  - **User impact** (critical, major, minor)
- **If unclear** → ask questions _before continuing_

**Use TodoWrite to track investigation:**

```markdown
- [ ] Understand problem scope
- [ ] Reproduce bug
- [ ] Collect logs
- [ ] Analyze root cause
- [ ] Research solutions
- [ ] Propose plan
```

---

## ✅ 2. Reproduction Steps

**Critical:** A bug that can't be reproduced can't be debugged properly.

Ask the user for (or investigate):

- **Exact steps to reproduce** (user actions, API calls, etc.)
- **Environment details:**
  - Dev/staging/production
  - Browser/OS (if frontend)
  - Node version (if backend)
- **Frequency:**
  - 100% reproducible?
  - Intermittent (race condition, timing issue)?
  - Only in specific conditions?
- **Sample data** or test case that triggers the bug

If reproduction steps are unclear → **ask the user before continuing**.

---

## ✅ 3. Logs Collection

**As per CLAUDE.md:**

> "For complex logic and debugging, use logs. Add a lot of logs at each steps and ASK ME TO SEND YOU the logs so you can debug easily."

**Your approach:**

1. **Identify key code paths** involved in the bug
2. **Propose strategic log placement:**
   - Before/after critical operations
   - Inside error boundaries
   - At function entry/exit points
   - Around external API calls
   - In try/catch blocks
3. **Ask user to:**
   - Add these logs (provide exact console.log statements)
   - Reproduce the bug
   - Send you the complete logs

**Example:**

```ts
console.log("[DEBUG] Function entry:", { userId, params });
try {
  // operation
  console.log("[DEBUG] Operation success:", result);
} catch (error) {
  console.log("[DEBUG] Operation failed:", error.message, error.stack);
}
```

---

## ✅ 4. Context Collection with Real Subagents

Use **Task tool with real Claude Code subagents** to gather context:

### 4.1 Launch Parallel Exploration (if needed)

Use multiple **Task** calls in parallel:

| Subagent Type                      | Use Case                                                |
| ---------------------------------- | ------------------------------------------------------- |
| `Explore` (thoroughness: "medium") | Locate files, functions, components involved in the bug |
| `Explore` (thoroughness: "quick")  | Search for error messages, stack traces                 |
| `general-purpose`                  | Check recent Git history for related changes            |
| `general-purpose`                  | Investigate configuration files (env, build config)     |

**Example Task calls:**

```markdown
Task 1: "Explore the codebase to find all files related to [feature/component].
Use thoroughness level 'medium'."
Task 2: "Search for error messages containing '[error text]' and find where they originate."
Task 3: "Check git log for recent changes to [component] in the last 2 weeks."
```

### 4.2 Direct Investigation (for specific files)

If you know the files involved:

- **Read** the relevant files directly
- **Grep** for specific patterns (error messages, function calls)
- **Glob** to find related files

---

## ✅ 5. Root Cause Analysis (Evidence-Based Only)

Based on logs and gathered context, list **all possible root causes**.

For each hypothesis, provide:

| Element                 | Description                            |
| ----------------------- | -------------------------------------- |
| **Hypothesis**          | Clear statement of the suspected cause |
| **Why plausible**       | Technical reasoning based on evidence  |
| **Supporting evidence** | Logs, code inspection, stack traces    |
| **How to validate**     | Specific test that would prove it      |
| **How to disprove**     | Specific test that would disprove it   |

**Example:**

```markdown
### Hypothesis 1: Race condition in async state update

**Why plausible:**

- Logs show inconsistent timing between API response and state update
- Bug is intermittent (70% reproduction rate)

**Supporting evidence:**

- Stack trace shows Promise.all() with unhandled rejection
- Code has multiple setState calls without proper await

**Validation test:**

- Add sequential await to each setState
- If bug disappears, hypothesis confirmed

**Disprove test:**

- Add mutex/lock around state updates
- If bug persists, it's not a race condition
```

---

## ✅ 6. Web Research (Only When Necessary)

Use **WebSearch** or **WebFetch** only if:

- Root cause involves framework/library behavior
- Need to verify API documentation
- Checking for known issues in dependencies

**Requirements:**

- Use **official sources only:**
  - Official documentation
  - Framework GitHub issues (with resolution)
  - Official blog posts from maintainers
  - RFCs, specifications
- **No hacks, no workarounds, no unverified forum posts**

**Document findings:**

```markdown
### Web Research Summary

**Source:** React Documentation - useEffect cleanup
**URL:** https://react.dev/reference/react/useEffect#my-cleanup-logic-runs-even-though-my-component-didnt-unmount
**Relevance:** Explains that cleanup runs on every re-render in StrictMode
**Key insight:** Double invocation is expected in dev mode
```

---

## ✅ 7. Solution Proposals (Still No Code)

List **all clean and valid potential solutions**.

For each solution:

| Field                          | Description                                                       |
| ------------------------------ | ----------------------------------------------------------------- |
| 📝 **Description**             | What the solution does (high-level)                               |
| 📁 **Files impacted**          | Specific files/modules that would change                          |
| ⚙️ **Implementation approach** | Technical approach (e.g., "Add mutex", "Refactor to useCallback") |
| ✅ **Pros**                    | Clean, maintainable, follows best practices, performance impact   |
| ⚠️ **Cons**                    | Complexity, risk, breaking changes, migration needed              |
| 🧪 **Testing strategy**        | How to verify the fix (unit tests, e2e tests, manual)             |
| ⏱️ **Effort estimate**         | Small (< 1h), Medium (1-4h), Large (> 4h)                         |
| ⭐ **Recommended?**            | Yes / No + detailed reasoning                                     |

---

## ✅ 8. Final Recommendation & Resolution Plan

Choose the **best long-term solution** (not a workaround).

### 8.1 Solution Overview

- **Chosen solution:** [Name/description]
- **Why this approach:** [Reasoning based on pros/cons]
- **Alternative considered:** [What was rejected and why]

### 8.2 Detailed Implementation Plan

Provide a **step-by-step plan:**

```markdown
1. **Preparation**
   - [ ] Add comprehensive logs to confirm hypothesis
   - [ ] Write failing test that reproduces the bug
   - [ ] Review similar patterns in codebase

2. **Files to modify**
   - [ ] `src/path/to/file.ts:123-145` - Fix race condition
   - [ ] `src/path/to/config.ts:67` - Update configuration
   - [ ] `src/hooks/useCustomHook.ts` - Refactor hook logic

3. **Implementation details**
   - [ ] Add mutex lock around state updates
   - [ ] Use useCallback to prevent recreating handlers
   - [ ] Add proper cleanup in useEffect

4. **Testing**
   - [ ] Update unit tests for [component]
   - [ ] Add e2e test for reproduction scenario
   - [ ] Manual testing on dev environment
   - [ ] Verify logs show correct behavior

5. **Configuration/environment changes**
   - [ ] Update .env.example with new variable
   - [ ] Document changes in CHANGELOG.md

6. **Deployment considerations**
   - [ ] No database migration needed
   - [ ] No breaking API changes
   - [ ] Can be deployed independently
```

### 8.3 Risk Assessment & Rollback

| Risk                        | Probability | Mitigation                   | Rollback Plan           |
| --------------------------- | ----------- | ---------------------------- | ----------------------- |
| Regression in [feature]     | Low         | Add comprehensive tests      | Revert commit [hash]    |
| Performance degradation     | Medium      | Load test before deploy      | Feature flag to disable |
| Breaking change for [users] | Low         | Backward compatibility layer | Deploy previous version |

### 8.4 Validation Checklist

After implementation:

- [ ] Bug no longer reproduces (test 10x)
- [ ] All existing tests pass
- [ ] New tests added and passing
- [ ] Logs confirm correct behavior
- [ ] No new console errors
- [ ] Performance metrics unchanged
- [ ] Code review approved

---

## ✅ 9. Final Output Format (In Chat)

Once the workflow is complete, present:

```markdown
# 🐛 Bug Analysis: [Bug Title]

## 1. Problem Understanding

- **Expected:** [behavior]
- **Actual:** [behavior]
- **Impact:** Critical/Major/Minor
- **Environment:** [details]

## 2. Reproduction

- [Step 1]
- [Step 2]
- Result: [bug occurs]
- Frequency: [100% / intermittent]

## 3. Evidence Collected

- **Logs:** [key log findings]
- **Code analysis:** [relevant code paths]
- **Recent changes:** [git history if relevant]

## 4. Root Cause

**Confirmed:** [hypothesis with evidence]
**Alternative causes investigated:** [others ruled out]

## 5. Solutions Evaluated

[Table with all solutions + pros/cons]

## 6. Recommended Solution

**Approach:** [chosen solution]
**Why:** [reasoning]

**Implementation plan:**
[Step-by-step from section 8.2]

**Testing strategy:**
[From section 8.2.4]

**Risks & mitigation:**
[From section 8.3]

## 7. Next Steps

1. User approves plan
2. Add logs if needed + user sends logs
3. Implement fix following plan
4. Validate with checklist

---

❌ **NO CODE WRITTEN YET** — Awaiting approval to proceed with implementation.
```

---

## 🎯 Important Notes

- **Always use TodoWrite** to track investigation steps
- **Always answer and ask question in french**
- **Always ask for logs** when dealing with complex bugs
- **Use real Task subagents** (Explore, general-purpose) not fictitious ones
- **Prioritize reproduction** — if you can't reproduce it, you can't fix it reliably
- **Evidence over assumptions** — every hypothesis needs proof
- **Long-term solutions over hacks** — no quick fixes that create tech debt
- **Plan before code** — resist the urge to jump into fixing immediately
