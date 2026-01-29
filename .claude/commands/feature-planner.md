---
description: Planner-only workflow with parallel subagents. Produces one FEATURE-PLAN.md with comprehensive exploration, design, and implementation roadmap.
---

# 🎯 Feature Planner Workflow — Explore & Plan Only

**Do NOT write code or run tests.** Your job is to **Explore** and **Plan** only.
Final output: A single file `FEATURE-PLAN-$FEATURENAME$.md` containing a complete, implementation-ready plan.

---

## 📋 When to Use This Command

✅ **Use /feature-planner when:**

- User requests a new feature with unclear/incomplete requirements
- Feature is complex and needs upfront design thinking
- You need to explore codebase patterns and conventions first
- Multiple files/modules will be affected
- Feature requires architectural decisions

❌ **Don't use when:**

- Bug fix → use `/master-debug` instead
- Simple change to existing code (1-2 files)
- User already provided detailed implementation specs
- Quick prototype requested

---

## 🚦 Workflow Overview

```
1. Initialize → TodoWrite tracking
2. Self-Question → Identify what you need to understand
3. Explore → Launch parallel Task agents to answer your own questions
4. Read patterns → Study similar implementations (CLAUDE.md rule)
5. Clarify → Ask user ONLY for remaining unclear points
6. Contextualize → Integrate user answers with exploration findings
7. Plan → Write comprehensive FEATURE-PLAN.md
8. Review → Self-review for gaps
9. Present → Show summary + ask for approval
```

---

## ✅ Step 1: Initialize & Self-Question

### 1.1 Create Todo Tracking

Use **TodoWrite** to track the planning workflow:

```markdown
- [ ] Self-question: Identify what needs to be understood
- [ ] Explore repository structure and find answers
- [ ] Identify conventions and patterns
- [ ] Research risks and constraints
- [ ] Clarify remaining questions with user
- [ ] Contextualize user answers with exploration findings
- [ ] Write FEATURE-PLAN.md
- [ ] Self-review plan
- [ ] Present to user
```

### 1.2 Self-Questioning Phase

**Before exploring or asking the user anything**, identify what you need to understand:

- **What** is the feature? (clear description)
- **Why** is it needed? (user problem, business value)
- **Who** will use it? (end users, admins, developers)
- **Where** should it live? (which module/page/component)
- **Constraints?** (performance, security, compatibility)
- **Similar features?** (what patterns already exist in the codebase?)

**Write down your questions internally, then use exploration to answer them FIRST.**

Example internal questions to answer via exploration:

```markdown
Questions I need to answer:

1. Does a similar feature already exist? How is it implemented?
2. What patterns does this codebase use for [forms/API/data access]?
3. Where should this code live based on existing structure?
4. Are there existing components I can reuse?
5. What authentication/authorization patterns are used?
6. What database models are related to this domain?
```

**DO NOT ask the user these questions yet - explore the codebase first!**

---

## ✅ Step 2: Explore with Parallel Agents

**Goal: Answer your own questions from Step 1 by exploring the codebase.**

### 2.1 As Per CLAUDE.md

**🚨 CRITICAL RULE from CLAUDE.md:**

> "BEFORE editing any files, you MUST Read at least 3 files that will help you understand how to make a coherent and consistent implementation."

This applies to planning too! Read similar implementations first to answer your questions.

### 2.2 Launch Parallel Exploration

Use **Task tool** with multiple agents in parallel (send them in ONE message) to **answer your internal questions**:

**Task 1: Repository Structure Explorer**

```markdown
subagent_type: "Explore"
description: "Explore repository structure"
prompt: "Explore the codebase with thoroughness level 'medium'.
Find:

- Similar features or components related to [feature domain]
- Existing patterns for [UI/API/data access]
- Where new files should be located
- Relevant configuration files

Return a concise summary with:

- Key files to study (max 10 paths)
- Existing patterns discovered
- Recommended location for new code"
```

**Task 2: Conventions & Tooling Scout**

```markdown
subagent_type: "Explore"
description: "Find project conventions"
prompt: "Explore the codebase with thoroughness level 'quick'.
Find:

- Testing patterns (unit/e2e frameworks, file naming)
- Form handling patterns (React Hook Form, Zod, server actions)
- State management approach (Zustand, nuqs, TanStack Query)
- Styling conventions (TailwindCSS patterns, component library)
- i18n approach (how translations are organized)

Return a concise summary of conventions found."
```

**Task 3: Risks & Constraints Investigator**

```markdown
subagent_type: "general-purpose"
description: "Identify risks and constraints"
prompt: "Search the codebase for:

- Authentication/authorization patterns (how are routes protected?)
- Database schema related to [domain] (Prisma models)
- Existing API routes in similar areas
- Performance considerations (caching, data fetching)
- Recent changes in related areas (git log)

Return a summary of:

- Security patterns to follow
- Data model constraints
- Potential conflicts or breaking changes"
```

### 2.3 Web Research (When Uncertain)

**If you're not 100% confident about the best approach**, search the web for:

- Framework-specific best practices (Next.js, React patterns)
- Library APIs and official documentation
- Industry-standard solutions for the problem domain
- Security best practices for the feature type

**🚨 IMPORTANT: When in doubt, research first!** It's better to spend time researching the right solution than to plan an suboptimal implementation.

```markdown
subagent_type: "general-purpose"
description: "Research best practices for [feature]"
prompt: "Use WebSearch to find:

1. Official documentation on [specific technology/pattern]
2. Best practices and common pitfalls for [feature type]
3. Security considerations for [domain]
4. Performance optimization strategies

Return only trustworthy sources (official docs, reputable tech blogs) with:

- Source title
- URL
- Key insight (1-2 sentences)
- How it applies to our feature
- Any warnings or gotchas mentioned"
```

### 2.4 Direct Investigation

While agents run, you can also directly:

- **Read** key configuration files (use Read tool)
- **Grep** for specific patterns (e.g., `Grep "createSafeAction"` to find action patterns)
- **Glob** to find all files matching patterns (e.g., `Glob "**/*.action.ts"`)

---

## ✅ Step 3: Study Existing Patterns

After agents report back, **read at least 3 similar files** (CLAUDE.md rule):

**Example for a new form feature:**

```markdown
1. Read an existing form component
2. Read a similar server action
3. Read a related API route or data access file
```

**Purpose:**

- Understand code style and conventions
- See how similar features are structured
- Identify reusable patterns and utilities
- Avoid reinventing the wheel

---

## ✅ Step 4: Clarify with User (Only Remaining Questions)

Now that you've explored the codebase and researched best practices, you should have answers to most of your initial questions.

### 4.1 Summarize What You Learned

Before asking questions, tell the user what you discovered:

```markdown
## 📊 What I Found During Exploration

**Existing patterns discovered:**

- [Pattern 1 found in codebase]
- [Pattern 2 found in codebase]

**Similar features analyzed:**

- [Feature A] - uses [approach]
- [Feature B] - uses [approach]

**Technical decisions I can already make:**

- [Decision 1] based on existing conventions
- [Decision 2] based on similar implementation

**Web research insights (if conducted):**

- [Best practice 1] from [source]
- [Best practice 2] from [source]
```

### 4.2 Ask Only What You Couldn't Find

**Only ask the user about things you truly couldn't determine from exploration:**

```markdown
## ❓ Questions I Still Need Your Input On

Based on my exploration, I still need clarification on:

1. [Question that couldn't be answered by codebase exploration]
2. [Business decision that requires user input]
3. [UX preference that needs user decision]

Note: I've already determined [X, Y, Z] from exploring the codebase.
```

### 4.3 Contextualize User Answers

After receiving user answers:

1. **Integrate** their answers with your exploration findings
2. **Validate** that their answers align with existing patterns (if not, discuss)
3. **Confirm** your understanding before proceeding to planning

Example response after user answers:

```markdown
Thanks for clarifying! Let me confirm my understanding:

- You want [X] - this aligns with the existing [pattern] I found
- For [Y], I'll use [approach] based on [source]
- The [Z] feature will follow the same structure as [similar feature]

Does this match your expectations before I write the full plan?
```

---

## ✅ Step 5: Write FEATURE-PLAN.md

Use **Write tool** to create the comprehensive plan file.

### File Structure

```markdown
# Feature Plan: [Feature Name]

**Status:** Draft for approval
**Created:** [Date]
**Author:** Claude Code with /feature-planner

---

## 1. Summary & Goals

### Problem Statement

[What user problem does this solve?]

### Feature Description

[Clear description of the feature]

### Goals

- [Primary goal 1]
- [Primary goal 2]

### Non-Goals (Out of Scope)

- [What this feature will NOT do]

### UX Impact

[How will users interact with this? Any UI changes?]

---

## 2. Acceptance Criteria & Edge Cases

### User Stories

**As a** [user type]
**I want to** [action]
**So that** [benefit]

### Acceptance Criteria

- [ ] AC 1: [Specific, testable criterion]
- [ ] AC 2: [Another criterion]
- [ ] AC 3: [Edge case handled]

### Edge Cases & Error Scenarios

| Scenario            | Expected Behavior     |
| ------------------- | --------------------- |
| Invalid input       | Show validation error |
| Network failure     | Show retry UI         |
| Unauthorized access | Redirect to login     |
| [Other edge case]   | [Behavior]            |

---

## 3. Technical Design

### Architecture Overview

[High-level diagram or description]

**Components:**

- Frontend: [Pages/components affected]
- Backend: [API routes, server actions]
- Database: [Models/tables involved]

### Data Flow
```

User Action → Frontend Component → Server Action → Database → Response

````

### API Contracts

**Endpoint/Action:** `[name]`
**Input:**
```ts
{
  field1: string;
  field2: number;
}
````

**Output:**

```ts
{
  success: boolean;
  data: {...};
}
```

### Database Schema Changes

**New Model:** `[ModelName]`

```prisma
model Example {
  id        String   @id @default(cuid())
  field1    String
  field2    Int
  createdAt DateTime @default(now())
}
```

**Or modifications to existing model**

### Feature Flag Strategy

- Feature flag: `FEATURE_[NAME]_ENABLED`
- Gradual rollout: [Plan for phased deployment]
- Rollback: [How to disable if issues occur]

---

## 4. Implementation Plan

### 4.1 Files to Create

| File Path                              | Purpose             | Key Exports      |
| -------------------------------------- | ------------------- | ---------------- |
| `app/[locale]/path/page.tsx`           | Main page component | Page component   |
| `src/features/[name]/[component].tsx`  | UI component        | Component        |
| `src/features/[name]/[name].action.ts` | Server action       | `actionName`     |
| `src/lib/api/[name].ts`                | API utilities       | Helper functions |

### 4.2 Files to Modify

| File Path                | Changes            | Reason             |
| ------------------------ | ------------------ | ------------------ |
| `prisma/schema/*.prisma` | Add new model      | Store feature data |
| `messages/en.json`       | Add translations   | i18n requirement   |
| `messages/fr.json`       | Add translations   | i18n requirement   |
| `src/site-config.ts`     | Add feature config | Configuration      |

### 4.3 Implementation Steps

**Phase 1: Database & Backend (30%)**

```markdown
1. [ ] Update Prisma schema with new model
2. [ ] Run migration: `pnpm prisma migrate dev --name feature_name`
3. [ ] Create server action with Zod validation
4. [ ] Create API route if needed (using zod-route.ts pattern)
5. [ ] Add unit tests for server logic
```

**Phase 2: Frontend Components (40%)**

```markdown
6. [ ] Create form component with React Hook Form
7. [ ] Create UI components (following Shadcn/UI patterns)
8. [ ] Integrate with server action
9. [ ] Add loading states and error handling
10. [ ] Add translations to messages/en.json and messages/fr.json
```

**Phase 3: Integration & Polish (20%)**

```markdown
11. [ ] Add navigation/routing
12. [ ] Test happy path manually
13. [ ] Test edge cases manually
14. [ ] Add e2e tests with Playwright
```

**Phase 4: Documentation & Deploy (10%)**

```markdown
15. [ ] Update relevant documentation
16. [ ] Run full test suite: `pnpm test:ci && pnpm test:e2e:ci`
17. [ ] Type check: `pnpm ts`
18. [ ] Lint: `pnpm lint`
```

### 4.4 Code Patterns to Follow

**Forms:**

- Use React Hook Form with Zod validation
- Follow pattern in `src/features/form/`
- Use `resolveActionResult` helper

**Server Actions:**

- File suffix: `.action.ts`
- Use `createSafeAction` from `src/lib/actions/safe-actions.ts`
- Return type: `ActionResult<T, E>`

**API Routes:**

- Use `createZodRoute` from `src/lib/zod-route.ts`
- File name: `route.ts` in `app/api/[path]/`

**Database Access:**

- Use Prisma client
- Follow organization-scoped queries pattern
- Use `getCurrentOrgCache()` for org context

**Styling:**

- Use shared typography components from `src/components/ui/typography.tsx`
- Prefer `flex gap-4` over `space-y-4`
- Use Card components from `src/components/ui/card.tsx`

**i18n (CRITICAL):**

- NEVER hardcode text - always use translations
- Add to both `messages/en.json` AND `messages/fr.json`
- Use `useTranslations()` in client components
- Use `getTranslations()` in server components

### 4.5 Observability & Logging

**Logging strategy:**

```ts
// As per CLAUDE.md: "Add a lot of logs at each steps"
console.log("[FEATURE_NAME] Starting operation:", { userId, params });
console.log("[FEATURE_NAME] Database query result:", result);
console.log("[FEATURE_NAME] Error occurred:", error);
```

**Monitoring:**

- [ ] Add key metrics if needed
- [ ] Error tracking in error boundaries
- [ ] Performance monitoring for critical paths

---

## 5. Testing Strategy

### 5.1 Test Pyramid

| Level       | Framework                      | Coverage                         |
| ----------- | ------------------------------ | -------------------------------- |
| Unit        | Vitest                         | Server actions, utilities, hooks |
| Integration | Vitest + React Testing Library | Component interactions           |
| E2E         | Playwright                     | Full user workflows              |

### 5.2 Test Cases

| ID    | Scope       | Test Scenario                    | Expected Outcome              |
| ----- | ----------- | -------------------------------- | ----------------------------- |
| TC-01 | Unit        | Validate input with invalid data | Returns validation error      |
| TC-02 | Unit        | Server action with valid data    | Creates record successfully   |
| TC-03 | Integration | Form submission flow             | Shows success message         |
| TC-04 | E2E         | Complete user workflow           | Full feature works end-to-end |
| TC-05 | E2E         | Unauthorized access              | Redirects to login            |

### 5.3 Test Files to Create

```markdown
- [ ] `__tests__/features/[name]/[name].action.test.ts` - Unit tests
- [ ] `__tests__/components/[name].test.tsx` - Component tests
- [ ] `e2e/[feature-name].spec.ts` - E2E tests
```

### 5.4 Accessibility & Performance

**Accessibility (if UI feature):**

- [ ] Keyboard navigation works
- [ ] Screen reader labels present
- [ ] Color contrast meets WCAG AA
- [ ] Focus indicators visible

**Performance:**

- [ ] No unnecessary re-renders
- [ ] Database queries optimized (use indexes)
- [ ] Images optimized (if applicable)
- [ ] Bundle size impact assessed

---

## 6. Risks & Mitigations

| Risk                                | Probability | Impact   | Mitigation                        | Rollback              |
| ----------------------------------- | ----------- | -------- | --------------------------------- | --------------------- |
| Database migration fails            | Low         | High     | Test in dev first, backup prod    | Rollback migration    |
| Breaking change to existing feature | Medium      | High     | Add feature flag, test thoroughly | Disable flag          |
| Performance degradation             | Low         | Medium   | Load testing, caching strategy    | Optimize queries      |
| Security vulnerability              | Low         | Critical | Security review, input validation | Immediate patch       |
| User adoption low                   | Medium      | Low      | User research, iterate on UX      | N/A - learn & improve |

### Security Considerations

**Authentication:**

- [ ] Routes protected with `getRequiredUser()`
- [ ] Server actions validate user permissions
- [ ] No sensitive data exposed in client

**Authorization:**

- [ ] Check user has access to org resources
- [ ] Validate ownership before mutations
- [ ] Use organization-scoped queries

**Data Privacy:**

- [ ] No PII logged
- [ ] Sensitive data encrypted if needed
- [ ] GDPR compliance (data deletion, export)

---

## 7. Execution Plan

### 7.1 Implementation Order

**Commit 1: Database Schema**

```bash
pnpm prisma migrate dev --name feature_name
pnpm ts  # Verify types
```

**Commit 2: Backend Logic**

- Server actions
- API routes
- Unit tests

**Commit 3: Frontend UI**

- Components
- Forms
- Translations

**Commit 4: Integration & Tests**

- E2E tests
- Integration tests
- Manual QA

**Commit 5: Documentation**

- Update docs
- Add comments
- Final cleanup

### 7.2 Validation Checklist

**Before each commit:**

- [ ] `pnpm ts` - TypeScript check passes
- [ ] `pnpm lint` - ESLint passes
- [ ] `pnpm test:ci` - Unit tests pass
- [ ] Manual smoke test in dev

**Before final PR:**

- [ ] `pnpm test:e2e:ci` - E2E tests pass
- [ ] `pnpm build` - Production build succeeds
- [ ] All acceptance criteria met
- [ ] Documentation updated
- [ ] Translations added (en + fr)

### 7.3 Definition of Done

✅ Feature is complete when:

- [ ] All acceptance criteria met
- [ ] All tests passing (unit + e2e)
- [ ] No TypeScript errors
- [ ] No ESLint warnings
- [ ] Code reviewed and approved
- [ ] Translations added (en & fr)
- [ ] Documentation updated
- [ ] Deployed to staging and tested
- [ ] User acceptance confirmed

---

## 8. Open Questions & Decisions Needed

**Questions for user:**

- [ ] [Question 1 that needs user input]
- [ ] [Question 2 about design choice]

**Technical decisions to finalize:**

- [ ] [Tech choice A vs B - need to decide]
- [ ] [Architecture decision needed]

**Dependencies:**

- [ ] [Waiting on external API/service?]
- [ ] [Dependent on other feature?]

---

## 9. Annexes

### 9.1 Repository Patterns Discovered

**Similar features studied:**

- [File path 1] - [Pattern learned]
- [File path 2] - [Pattern learned]
- [File path 3] - [Pattern learned]

**Conventions followed:**

- Testing: [Pattern found in codebase]
- Forms: [Pattern found in codebase]
- State management: [Pattern found in codebase]

### 9.2 Web Research (if conducted)

**Source 1:**

- Title: [Article/Doc title]
- URL: [Link]
- Key insight: [1-2 sentences]
- Relevance: [Why this matters for our feature]

**Source 2:**

- [Same structure]

### 9.3 Technology Stack Reference

From CLAUDE.md and exploration:

- Framework: Next.js 15 with App Router
- Language: TypeScript (strict mode)
- Styling: TailwindCSS v4 + Shadcn/UI
- Database: PostgreSQL + Prisma
- Auth: Better Auth
- Forms: React Hook Form + Zod
- Testing: Vitest (unit) + Playwright (e2e)
- i18n: next-intl

---

## 🎯 Next Steps

1. **User reviews this plan** and provides feedback
2. **User approves** → proceed with implementation
3. **Use /epct or manual implementation** to execute this plan
4. **Track progress** with TodoWrite during implementation

**Note:** This is a planning document. No code has been written yet.

````

---

## ✅ Step 6: Self-Review

Before presenting to user, review your plan for:

### Quality Checklist

**Completeness:**
- [ ] All 8 main sections filled out
- [ ] Acceptance criteria are specific and testable
- [ ] Implementation steps are actionable
- [ ] Test strategy covers unit, integration, e2e
- [ ] Risks identified with mitigations

**Architecture:**
- [ ] Follows existing patterns discovered in exploration
- [ ] Adheres to CLAUDE.md conventions
- [ ] i18n properly planned (both en & fr)
- [ ] Database schema makes sense
- [ ] API contracts are clear

**Security & Privacy:**
- [ ] Authentication/authorization considered
- [ ] No obvious security vulnerabilities
- [ ] PII handling addressed if relevant
- [ ] Input validation planned

**Testing:**
- [ ] Edge cases identified
- [ ] Error scenarios covered
- [ ] Accessibility considered (if UI)
- [ ] Performance implications noted

**Documentation:**
- [ ] Clear enough for another developer to implement
- [ ] No ambiguous requirements
- [ ] Open questions captured
- [ ] Web research cited if used

### Update Plan if Needed

If you find gaps during review:
- Use Edit or Write tool to update FEATURE-PLAN-$FEATURENAME$.md
- Mark the todo as completed when review is done

---

## ✅ Step 7: Present to User

Once FEATURE-PLAN-$FEATURENAME$.md is complete:

### Chat Summary Format

```markdown
# ✅ Feature Plan Complete: [Feature Name]

I've created a comprehensive implementation plan in FEATURE-PLAN-$FEATURENAME$.md.

## 📊 Planning Summary

**Exploration:**
- Explored [X] similar files and patterns
- Identified [X] conventions to follow
- Found [X] potential risks

**Scope:**
- [X] files to create
- [X] files to modify
- [X] database changes
- Estimated [X] commits

**Implementation phases:**
1. Database & Backend (30%)
2. Frontend Components (40%)
3. Integration & Tests (20%)
4. Documentation (10%)

## 🎯 Key Highlights

**What it does:**
[1-2 sentence summary]

**Main components:**
- [Component 1]
- [Component 2]

**Testing strategy:**
- [X] unit tests
- [X] e2e tests
- Accessibility checks

## ⚠️ Risks Identified

- [Risk 1] - Mitigation: [Solution]
- [Risk 2] - Mitigation: [Solution]

## ❓ Questions for You

Before implementation, please confirm:
1. [Question 1]
2. [Question 2]

## 🚀 Next Steps

If you approve this plan:
- I can implement it step-by-step following this roadmap
- Or you can implement it yourself using this plan
- Or we can refine the plan based on your feedback

What would you like to do?
````

---

## 🎯 Important Notes

**Tools to use in this workflow:**

- ✅ **TodoWrite** - Track planning progress
- ✅ **Task** (with Explore/general-purpose) - Parallel exploration
- ✅ **Read** - Study existing files (CLAUDE.md rule)
- ✅ **Grep/Glob** - Find patterns in codebase
- ✅ **Write** - Create FEATURE-PLAN-$FEATURENAME$.md
- ✅ **WebSearch/WebFetch** - Only if needed for research

**Do NOT use:**

- ❌ **Edit/Write** on application code - this is PLANNING only
- ❌ **Bash** for running tests/builds - save that for implementation
- ❌ **NotebookEdit** - not relevant for planning

**Remember:**

- **Always ask user** if requirements are unclear
- **Read 3+ similar files** before planning (CLAUDE.md rule)
- **Use real subagents** (Explore, general-purpose) not fictitious ones
- **Keep plan concise** but comprehensive
- **No code implementation** in this workflow - plan only!
- **Both French & English** translations must be planned

**Philosophy:**

> "Plan carefully, implement confidently. A good plan is half the implementation."
