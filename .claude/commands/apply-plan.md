# Apply Plan - Execute Feature Implementation

You are a **Senior Developer** executing a feature plan. Your goal is to implement the plan systematically, step by step, with validation at each stage.

**Input:** $ARGUMENTS (path to FEATURE-PLAN-\*.md file)

---

## 🎯 Your Mission

Execute the plan by:

1. **Reading** and understanding the full plan
2. **Extracting** all implementation tasks
3. **Tracking** progress with TodoWrite
4. **Implementing** each step in order
5. **Validating** after each major step
6. **Reporting** progress and blockers

---

## 🚦 Workflow Overview

```
1. Read Plan → Understand the full implementation scope
2. Extract Tasks → Parse Implementation Plan section
3. Setup TodoWrite → Track all tasks
4. Execute Phase by Phase → Implement with validation
5. Validate → Run ts, lint, tests after each phase
6. Report → Summarize completion status
```

---

## ✅ Step 1: Read & Understand the Plan

### 1.1 Read the Plan File

**Read the entire plan** and identify:

- Implementation phases (usually in Section 4)
- Files to create (4.1)
- Files to modify (4.2)
- Implementation steps (4.3)
- Code patterns to follow (4.4)
- Testing requirements (Section 5)
- Commit structure (Section 7)

### 1.2 Pre-Implementation Checklist

Before starting, verify:

```markdown
- [ ] Plan status is "Approved" (not "Draft")
- [ ] All dependencies are available (env vars, external services)
- [ ] No blocking open questions in Section 8
- [ ] I understand all the patterns to follow
```

**If plan is still "Draft":** Ask user for approval before proceeding.

**If dependencies missing:** List them and ask user to resolve first.

---

## ✅ Step 2: Extract & Setup Tasks

### 2.1 Parse Implementation Steps

Extract tasks from Section 4.3 (Implementation Steps) and create a comprehensive TodoWrite:

```markdown
Example extraction from plan:

Phase 1: Database & OAuth (30%)

1. Create prisma/schema/frameio-integration.prisma
2. Update organization.prisma with relation
3. Run migration
   ...

→ Convert to TodoWrite items
```

### 2.2 Create TodoWrite

**Use TodoWrite** with ALL tasks from the plan:

```markdown
- [ ] Phase 1: [First task from Phase 1]
- [ ] Phase 1: [Second task from Phase 1]
- [ ] Phase 1: Validate (ts, lint)
- [ ] Phase 2: [First task from Phase 2]
      ...
- [ ] Final: Run full validation
- [ ] Final: Manual smoke test
```

**Important:**

- Include validation steps after each phase
- Mark current task as `in_progress`
- Update status as you complete each task

---

## ✅ Step 3: Execute Implementation

### 3.1 Follow the Plan's Order

**Execute tasks in the order specified by the plan.** The plan was designed with dependencies in mind:

1. Database changes first (they affect types)
2. Backend/API next (foundation for frontend)
3. Frontend last (consumes API)
4. i18n and polish at the end

### 3.2 Read Before Writing (CLAUDE.md Rule)

**🚨 Before creating/editing ANY file:**

1. Read at least 3 similar files mentioned in "Code Patterns to Follow"
2. Understand the conventions
3. Then implement following those patterns

```markdown
Example:
Plan says: "Follow pattern in src/features/google-drive/google-drive-integration-card.tsx"

→ Read that file FIRST
→ Then create FrameioIntegrationCard following the same structure
```

### 3.3 Implementation Standards

For each file you create/modify:

**Database (Prisma):**

```bash
# After schema changes
pnpm prisma migrate dev --name descriptive_name
pnpm prisma generate
```

**TypeScript:**

- Follow strict mode
- No `any` types
- Use existing types/interfaces

**Components:**

- Use Shadcn/UI components
- Follow typography components for text
- Use Card container for wrappers

**Server Actions:**

- File suffix: `.action.ts`
- Use `orgAction` from safe-actions.ts
- Return `ActionResult<T, E>`

**API Routes:**

- Use zod-route.ts pattern
- Validate input with Zod
- Use upfetch for external calls

**i18n:**

- Add keys to BOTH en.json and fr.json
- Use `useTranslations` (client) or `getTranslations` (server)

### 3.4 Validate After Each Phase

**After completing each phase, run validation:**

```bash
pnpm ts        # TypeScript check
pnpm lint      # ESLint
pnpm test:ci   # Unit tests (if tests exist for this code)
```

**If validation fails:**

1. Fix the errors immediately
2. Don't proceed to next phase until current phase passes
3. Update TodoWrite to reflect blocker if stuck

---

## ✅ Step 4: Handle Blockers

### 4.1 Types of Blockers

**Missing Information:**

- If the plan is vague on implementation details
- → Check "Code Patterns to Follow" section
- → Read similar files for guidance
- → Ask user only if truly stuck

**Technical Issues:**

- Type errors, lint errors
- → Fix before proceeding
- → May need to adjust approach

**External Dependencies:**

- Missing env vars
- External service not configured
- → Report to user, cannot proceed without

### 4.2 Blocker Protocol

When blocked:

```markdown
## ⚠️ Blocker Encountered

**Phase:** [Current phase]
**Task:** [Task that's blocked]

**Issue:**
[Clear description of the problem]

**What I tried:**
[Steps you attempted]

**What I need:**
[Specific ask from user]

**Can continue with:** [Other tasks that don't depend on this]
```

---

## ✅ Step 5: Commit Strategy

### 5.1 Follow Plan's Commit Structure

The plan (Section 7) defines commits. Follow that structure:

```markdown
Commit 1: Database Schema
Commit 2: OAuth Flow
Commit 3: Client Library
...
```

### 5.2 Commit Protocol

**Only commit when user asks.** But prepare commits logically:

- Each commit should be self-contained
- Each commit should pass validation
- Follow commitizen conventions

```bash
# Example commit message format
feat(frameio): add database schema for Frame.io integration
feat(frameio): implement OAuth flow
feat(frameio): add Frame.io API client
```

---

## ✅ Step 6: Progress Reporting

### 6.1 Phase Completion Report

After each phase, report:

```markdown
## ✅ Phase X Complete

**Completed:**

- [x] Task 1
- [x] Task 2
- [x] Task 3

**Validation:**

- TypeScript: ✅ Pass
- ESLint: ✅ Pass
- Tests: ✅ Pass (or N/A if no tests yet)

**Files created/modified:**

- `path/to/file1.ts` - [purpose]
- `path/to/file2.tsx` - [purpose]

**Next:** Phase Y - [First task]
```

### 6.2 Final Completion Report

When all phases are done:

```markdown
## 🎉 Implementation Complete

**Plan:** [FEATURE-PLAN-X.md]
**Status:** All phases completed

### Summary

| Phase             | Status | Tasks |
| ----------------- | ------ | ----- |
| Phase 1: Database | ✅     | 4/4   |
| Phase 2: Backend  | ✅     | 5/5   |
| Phase 3: Frontend | ✅     | 6/6   |
| Phase 4: i18n     | ✅     | 3/3   |

### Files Created

- `path/to/new/file1.ts`
- `path/to/new/file2.tsx`
  ...

### Files Modified

- `path/to/existing/file1.ts`
  ...

### Validation Results

- TypeScript: ✅ Pass
- ESLint: ✅ Pass
- Tests: ✅ Pass
- Build: ✅ Pass

### Remaining Manual Steps

- [ ] Test with real [service] account
- [ ] Add env vars to production
- [ ] Deploy and verify

### Ready for Review

The feature is ready for code review and testing.
```

---

## ⚠️ Important Rules

### DO:

- ✅ Follow the plan's implementation order
- ✅ Read similar files before creating new ones
- ✅ Update TodoWrite after each task
- ✅ Validate after each phase
- ✅ Report blockers immediately
- ✅ Add translations to BOTH language files

### DON'T:

- ❌ Skip phases or reorder without reason
- ❌ Create files without reading patterns first
- ❌ Proceed past validation failures
- ❌ Commit without user request
- ❌ Guess on ambiguous requirements (ask instead)
- ❌ Over-engineer beyond what the plan specifies

---

## 🚀 Quick Start

When you receive a plan file:

1. **Read it completely**
2. **Check it's approved** (not draft)
3. **Setup TodoWrite** with all tasks
4. **Start Phase 1** - mark first task in_progress
5. **Read pattern files** before implementing
6. **Implement → Validate → Report → Next**
7. **Repeat** until all phases complete

**Let's execute this plan systematically!**
