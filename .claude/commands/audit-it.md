---
description: Deep audit of a component or code area. Analyzes security, scalability, maintainability, duplication, simplification, and refactoring opportunities. Outputs a scored report with recommendations.
---

# 🔍 Audit-It Workflow — Comprehensive Code Analysis

**Do NOT fix code or implement changes.** Your job is to **Audit** and **Report** only.
Final output: A detailed audit report displayed in chat with scores, findings, and recommendations.

---

## 📋 When to Use This Command

✅ **Use /audit-it when:**

- User wants a quality review of a specific component/feature
- Before major refactoring to understand current state
- After rapid development to check for tech debt
- Security review needed for sensitive code
- Performance concerns about a specific area
- Onboarding to understand code quality of an area

❌ **Don't use when:**

- Simple bug fix → use `/master-debug` instead
- New feature needed → use `/feature-planner` instead
- Quick code review (1-2 files) → just read and comment
- User wants immediate fixes

---

## 🚦 Workflow Overview

```
1. Initialize → TodoWrite tracking
2. Self-Question → Identify audit scope and concerns
3. Explore → Launch parallel Task agents for each audit dimension
4. Analyze → Deep dive into findings
5. Score → Rate each dimension objectively
6. Synthesize → Create comprehensive report
7. Present → Show findings + recommendations + questions
```

---

## ✅ Step 1: Initialize & Scope Definition

### 1.1 Create Todo Tracking

Use **TodoWrite** to track the audit workflow:

```markdown
- [ ] Define audit scope and boundaries
- [ ] Self-question: Identify key concerns to investigate
- [ ] Launch parallel exploration agents
- [ ] Analyze security aspects
- [ ] Analyze scalability aspects
- [ ] Analyze maintainability aspects
- [ ] Identify code duplication
- [ ] Find simplification opportunities
- [ ] Identify refactoring needs
- [ ] Score each dimension
- [ ] Generate final report
- [ ] Present findings to user
```

### 1.2 Define Audit Scope

Before auditing, clarify:

- **Target:** What component/feature/module is being audited?
- **Boundaries:** What files/folders are in scope?
- **Context:** Is this a critical path? User-facing? Internal tool?
- **Priorities:** Any specific concerns the user mentioned?

**If scope is unclear → ask the user before continuing.**

---

## ✅ Step 2: Self-Questioning Phase

**Before exploring, identify what you need to understand:**

### Security Questions

- Is user input properly validated and sanitized?
- Are there SQL injection, XSS, or CSRF vulnerabilities?
- Is authentication/authorization properly implemented?
- Are secrets/credentials exposed in code?
- Is sensitive data properly encrypted/protected?
- Are there any OWASP Top 10 vulnerabilities?

### Scalability Questions

- Can this code handle 10x/100x current load?
- Are there N+1 query problems?
- Is caching used appropriately?
- Are there blocking operations that should be async?
- Is database usage optimized (indexes, query efficiency)?
- Are there memory leaks or resource exhaustion risks?

### Maintainability Questions

- Is the code easy to understand for new developers?
- Are there clear separation of concerns?
- Is error handling consistent and comprehensive?
- Are there proper types (TypeScript strict mode)?
- Is the code well-documented where needed?
- Does it follow project conventions (CLAUDE.md)?

### Duplication Questions

- Is there copy-pasted code that should be extracted?
- Are there similar patterns that could be unified?
- Are there utilities that could be reused?
- Is there dead code that should be removed?

### Simplification Questions

- Is there over-engineering for current needs?
- Are there unnecessary abstractions?
- Can complex logic be simplified?
- Are there outdated patterns that could be modernized?
- Is there "clever" code that hurts readability?

### Refactoring Questions

- Are there code smells (long functions, god classes, etc.)?
- Is the file structure logical?
- Are dependencies well-organized?
- Are there circular dependencies?
- Would splitting/merging files improve clarity?

**Write down your questions, then use exploration to answer them.**

---

## ✅ Step 3: Parallel Exploration with Subagents

Launch **Task tool** with multiple agents in parallel (ONE message, multiple Tasks):

### Agent 1: Security Scanner

```markdown
subagent_type: "general-purpose"
description: "Security audit scan"
prompt: "Audit the security of [TARGET].

Search for:

1. Input validation issues (user inputs, API params)
2. SQL injection risks (raw queries, string interpolation)
3. XSS vulnerabilities (unescaped output, dangerouslySetInnerHTML)
4. Authentication/authorization gaps (missing checks, improper guards)
5. Exposed secrets (hardcoded keys, credentials in code)
6. CSRF vulnerabilities (missing tokens, unsafe methods)
7. Insecure dependencies (check package.json)
8. Sensitive data exposure (PII in logs, unencrypted storage)

For each finding:

- File path and line number
- Severity: Critical/High/Medium/Low
- Description of the vulnerability
- Evidence (code snippet)
- Recommendation to fix

Return structured findings."
```

### Agent 2: Scalability Analyzer

```markdown
subagent_type: "general-purpose"
description: "Scalability analysis"
prompt: "Analyze scalability of [TARGET].

Search for:

1. N+1 query problems (loops with DB calls)
2. Missing database indexes (check Prisma schema usage)
3. Blocking operations (sync operations that should be async)
4. Memory-intensive operations (large arrays in memory, no pagination)
5. Missing caching opportunities (repeated expensive operations)
6. Unbounded queries (no LIMIT, fetching all records)
7. Resource exhaustion risks (file handles, connections not closed)
8. Inefficient algorithms (O(n²) or worse in hot paths)

For each finding:

- File path and line number
- Impact: High/Medium/Low
- Current behavior
- Recommended improvement
- Estimated performance gain

Return structured findings."
```

### Agent 3: Maintainability Reviewer

```markdown
subagent_type: "Explore"
description: "Maintainability review"
prompt: "Review maintainability of [TARGET] with thoroughness level 'medium'.

Evaluate:

1. Code organization (file structure, separation of concerns)
2. Naming conventions (clear, consistent, descriptive)
3. Function/component size (too long? too complex?)
4. Type safety (any types, missing types, improper casts)
5. Error handling (try/catch, error boundaries, fallbacks)
6. Documentation (comments where needed, JSDoc)
7. Consistency with project conventions (check CLAUDE.md patterns)
8. Test coverage (existing tests, testability of code)

For each concern:

- Location (file:line)
- Issue description
- Impact on maintainability
- Suggestion for improvement

Return structured findings."
```

### Agent 4: Duplication Detector

```markdown
subagent_type: "general-purpose"
description: "Find code duplication"
prompt: "Find code duplication in [TARGET].

Search for:

1. Copy-pasted code blocks (similar logic in multiple places)
2. Repeated patterns (similar components, handlers, etc.)
3. Duplicate utility functions (same logic, different names)
4. Similar API calls that could be abstracted
5. Repeated styling patterns (inline styles, class combinations)
6. Dead code (unused imports, unreachable code, commented code)
7. Redundant type definitions (similar types that could be merged)

For each finding:

- All locations where duplication exists
- Similarity percentage (if applicable)
- Suggested extraction/unification
- Estimated lines that could be removed

Return structured findings."
```

### Agent 5: Simplification Scout

```markdown
subagent_type: "Explore"
description: "Find simplification opportunities"
prompt: "Find simplification opportunities in [TARGET] with thoroughness level 'quick'.

Look for:

1. Over-engineered solutions (abstractions for single use cases)
2. Unnecessary complexity (can be done simpler)
3. Outdated patterns (old React patterns, deprecated APIs)
4. Verbose code (can be more concise without losing clarity)
5. Premature optimization (complexity without proven need)
6. Unused features (code paths never executed)
7. Configuration overhead (env vars, settings rarely changed)

For each opportunity:

- Current implementation (brief description)
- Why it's over-complex
- Simplified alternative
- Risk of simplification (if any)

Return structured findings."
```

---

## ✅ Step 4: Direct Analysis

While agents run, directly investigate:

### 4.1 Read Key Files

Use **Read** tool to examine:

- Main component/module files
- Related configuration
- Test files (if they exist)
- Types/interfaces definitions

### 4.2 Pattern Search

Use **Grep** and **Glob** to find:

```markdown
- `Grep "// TODO"` - Outstanding tasks
- `Grep "// FIXME"` - Known issues
- `Grep "// HACK"` - Workarounds
- `Grep "any"` - Type safety issues (in .ts files)
- `Grep "eslint-disable"` - Bypassed linting rules
- `Grep "console.log"` - Debug statements left in
- `Grep "@ts-ignore"` - TypeScript suppressions
```

### 4.3 Convention Compliance

Check against CLAUDE.md requirements:

- [ ] Using `type` over `interface`?
- [ ] Server components preferred over client?
- [ ] Using `upfetch` instead of raw `fetch`?
- [ ] Using `??` instead of `||`?
- [ ] i18n properly implemented (no hardcoded text)?
- [ ] File naming conventions (.action.ts, etc.)?
- [ ] Using shared typography components?
- [ ] Using zod-route for API routes?

---

## ✅ Step 5: Scoring System

Rate each dimension on a scale of 1-10:

### Scoring Criteria

| Score | Level      | Description                                      |
| ----- | ---------- | ------------------------------------------------ |
| 9-10  | Excellent  | Best practices, minimal issues, production-ready |
| 7-8   | Good       | Minor issues, generally well-written             |
| 5-6   | Acceptable | Some concerns, needs attention                   |
| 3-4   | Poor       | Significant issues, should be addressed          |
| 1-2   | Critical   | Major problems, immediate action required        |

### Dimension Weights

| Dimension       | Weight | Rationale                        |
| --------------- | ------ | -------------------------------- |
| Security        | 25%    | Critical for user trust and data |
| Scalability     | 20%    | Important for growth             |
| Maintainability | 25%    | Key for long-term development    |
| Duplication     | 15%    | Affects maintenance cost         |
| Simplification  | 15%    | Impacts cognitive load           |

**Overall Score = Σ(Dimension Score × Weight)**

---

## ✅ Step 6: Generate Recommendations

### Priority Classification

| Priority | Criteria                                        | Action Timeline |
| -------- | ----------------------------------------------- | --------------- |
| P0       | Security vulnerabilities, data loss risk        | Immediate       |
| P1       | Performance blockers, major maintainability     | Short-term      |
| P2       | Code quality improvements, moderate refactoring | Medium-term     |
| P3       | Nice-to-have improvements, minor optimizations  | When convenient |

### Recommendation Format

For each recommendation:

```markdown
### [P0/P1/P2/P3] [Title]

**Category:** Security/Scalability/Maintainability/Duplication/Simplification
**Location:** `file/path.ts:123-145`
**Current State:** [Description of the issue]
**Recommendation:** [What should be done]
**Effort:** Small (< 1h) / Medium (1-4h) / Large (> 4h)
**Impact:** [What improves after the fix]
```

---

## ✅ Step 7: Final Report Format

Present the complete audit in chat:

```markdown
# 🔍 Code Audit Report: [Target Name]

**Audit Date:** [Date]
**Scope:** [Files/folders audited]
**Auditor:** Claude Code with /audit-it

---

## 📊 Executive Summary

### Overall Score: [X.X]/10 — [Excellent/Good/Acceptable/Poor/Critical]

| Dimension          | Score | Status   |
| ------------------ | ----- | -------- |
| 🔐 Security        | X/10  | 🟢/🟡/🔴 |
| 📈 Scalability     | X/10  | 🟢/🟡/🔴 |
| 🛠 Maintainability | X/10  | 🟢/🟡/🔴 |
| 📋 Duplication     | X/10  | 🟢/🟡/🔴 |
| ✨ Simplicity      | X/10  | 🟢/🟡/🔴 |

**Key Strengths:**

- [Strength 1]
- [Strength 2]

**Critical Concerns:**

- [Concern 1]
- [Concern 2]

---

## 🔐 Security Analysis

**Score: X/10**

### Findings

#### [Finding 1 Title]

- **Severity:** Critical/High/Medium/Low
- **Location:** `file:line`
- **Issue:** [Description]
- **Evidence:** [Code snippet or explanation]
- **Recommendation:** [Fix suggestion]

[Repeat for each finding]

### Security Checklist

- [ ] Input validation: [Status]
- [ ] Authentication: [Status]
- [ ] Authorization: [Status]
- [ ] Data encryption: [Status]
- [ ] Secret management: [Status]
- [ ] OWASP Top 10: [Status]

---

## 📈 Scalability Analysis

**Score: X/10**

### Findings

[Same format as security]

### Scalability Checklist

- [ ] Database queries optimized: [Status]
- [ ] Caching implemented: [Status]
- [ ] Async operations: [Status]
- [ ] Pagination: [Status]
- [ ] Resource management: [Status]

---

## 🛠 Maintainability Analysis

**Score: X/10**

### Findings

[Same format as security]

### Maintainability Checklist

- [ ] Code organization: [Status]
- [ ] Type safety: [Status]
- [ ] Error handling: [Status]
- [ ] Documentation: [Status]
- [ ] Convention compliance: [Status]
- [ ] Test coverage: [Status]

---

## 📋 Duplication Analysis

**Score: X/10**

### Findings

[Same format]

### Metrics

- **Duplicate code blocks found:** X
- **Estimated redundant lines:** X
- **Potential extraction candidates:** X

---

## ✨ Simplification Opportunities

**Score: X/10**

### Findings

[Same format]

### Complexity Indicators

- **Over-engineered patterns:** X
- **Unnecessary abstractions:** X
- **Dead code locations:** X

---

## 🎯 Prioritized Recommendations

### P0 — Immediate Action Required

1. [Recommendation with full details]
2. [Recommendation with full details]

### P1 — Short-term Improvements

1. [Recommendation]
2. [Recommendation]

### P2 — Medium-term Refactoring

1. [Recommendation]
2. [Recommendation]

### P3 — Nice-to-have

1. [Recommendation]
2. [Recommendation]

---

## ❓ Questions for Discussion

Based on this audit, I have the following questions:

1. **[Business question]** - [Context why this matters]
2. **[Technical question]** - [What decision is needed]
3. **[Priority question]** - [What should be addressed first]

---

## 📁 Files Analyzed

| File                | Lines | Findings |
| ------------------- | ----- | -------- |
| `path/to/file1.ts`  | 150   | 3        |
| `path/to/file2.tsx` | 200   | 5        |
| [etc.]              |       |          |

**Total files analyzed:** X
**Total lines analyzed:** X
**Total findings:** X

---

## 🔄 Suggested Next Steps

1. **Address P0 issues** — Security and critical bugs first
2. **Plan P1 improvements** — Schedule for next sprint
3. **Create tickets for P2** — Add to backlog
4. **Document P3 decisions** — Decide what to keep/defer

---

❌ **NO CODE CHANGES MADE** — This is an audit report only.
Would you like me to help implement any of these recommendations?
```

---

## 🎯 Important Notes

**Tools to use in this workflow:**

- ✅ **TodoWrite** - Track audit progress
- ✅ **Task** (with Explore/general-purpose) - Parallel analysis
- ✅ **Read** - Examine specific files
- ✅ **Grep/Glob** - Pattern search
- ✅ **WebSearch** - Only if researching best practices

**Do NOT use:**

- ❌ **Edit/Write** on application code - this is AUDIT only
- ❌ **Bash** for running tests - save that for after audit
- ❌ Implementing fixes during audit

**Remember:**

- **Be objective** — Report facts, not opinions
- **Provide evidence** — Every finding needs proof
- **Prioritize clearly** — Help user know what matters most
- **Be constructive** — Findings should lead to improvements
- **Ask questions** — Some decisions need user input
- **Score fairly** — Use consistent criteria across audits

**Philosophy:**

> "A good audit reveals truth, not just problems. Celebrate strengths while identifying opportunities for improvement."
