---
description: Multi-agent orchestrated workflow. Agent 1 creates plan, Agent 2 challenges it, Agent 1 revises based on feedback + web research. Produces a battle-tested FEATURE-PLAN.md.
---

# 🎯 Orchestrated Feature Planner — Multi-Agent Workflow

**Workflow:** Plan → Challenge → Research → Revise → User Questions → Final Plan

This command orchestrates **multiple agents** to produce a **battle-tested feature plan**:

1. **Planner Agent** creates the initial feature plan
2. **Challenger Agent** critically reviews and finds weaknesses
3. **Planner Agent** revises based on feedback + web research for best practices
4. **Ask User** for remaining questions
5. **Final Plan** integrates all feedback

---

## 🚦 Workflow Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    ORCHESTRATOR (You)                            │
└─────────────────────────────────────────────────────────────────┘
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     │                     │
┌───────────────┐             │             ┌──────────────────┐
│  PLANNER      │             │             │  CHALLENGER      │
│  AGENT        │─────────────┼────────────▶│  AGENT           │
│               │   FEATURE-  │             │                  │
│  Creates      │   PLAN.md   │             │  Reviews &       │
│  initial plan │             │             │  critiques plan  │
└───────────────┘             │             └──────────────────┘
        ▲                     │                     │
        │                     │                     │
        │           PLAN-REVIEW.md                  │
        │                     │                     │
        └─────────────────────┴─────────────────────┘
                              │
                              ▼
                    ┌───────────────┐
                    │  REVISION     │
                    │  PHASE        │
                    │               │
                    │  + Web Search │
                    │  + User Q&A   │
                    └───────────────┘
                              │
                              ▼
                    FEATURE-PLAN-FINAL.md
```

---

## ✅ Step 1: Initialize Orchestration

### 1.1 Create Master Todo

Use **TodoWrite** to track the entire orchestration:

```markdown
- [ ] Phase 1: Launch Planner Agent to create initial plan
- [ ] Phase 2: Launch Challenger Agent to review plan
- [ ] Phase 3: Research best practices online
- [ ] Phase 4: Revise plan based on feedback
- [ ] Phase 5: Ask user remaining questions
- [ ] Phase 6: Finalize and present plan
```

### 1.2 Understand the Feature Request

Before launching agents, confirm you understand:

- **What** is being requested?
- **Why** is it needed?
- **Any constraints** mentioned?

If the request is unclear, **ask clarifying questions FIRST**.

---

## ✅ Step 2: Launch Planner Agent (Phase 1)

### 2.1 Create Initial Feature Plan

Launch a **feature-planner** agent to create the initial plan:

```markdown
**Task tool call:**
subagent_type: "feature-planner"
description: "Create initial feature plan for [FEATURE]"
prompt: |
Execute the /feature-planner workflow for the following feature request:

**Feature:** $ARGUMENTS

**Instructions:**

1. Follow the complete /feature-planner workflow
2. Use parallel Explore agents to understand the codebase
3. Read at least 3 similar files before planning (CLAUDE.md rule)
4. Research best practices if uncertain
5. Create a comprehensive FEATURE-PLAN-[NAME].md file
6. Include all 9 sections from the template

**Important:**

- DO NOT ask the user questions - make reasonable assumptions
- Document any assumptions in Section 8 "Open Questions"
- Focus on creating a complete, implementable plan

**Output:** Return the path to the created FEATURE-PLAN-[NAME].md file and a brief summary.
```

### 2.2 Wait for Planner Completion

After the agent completes:

1. **Read the created plan file** to understand what was proposed
2. **Note the file path** for the Challenger agent
3. **Mark Phase 1 complete** in TodoWrite

---

## ✅ Step 3: Launch Challenger Agent (Phase 2)

### 3.1 Critical Review of Plan

Launch a **challenge-plan** agent to find weaknesses:

```markdown
**Task tool call:**
subagent_type: "general-purpose"
description: "Challenge and review feature plan"
prompt: |
Execute the /challenge-plan workflow for the plan at: [PLAN_FILE_PATH]

**Your mission:**

1. Read the entire plan thoroughly
2. Launch parallel Explore agents to validate assumptions against codebase
3. Research industry best practices for this type of feature
4. Identify issues by severity (Critical/Major/Minor/Questions)
5. Propose concrete improvements and alternatives

**Focus areas:**

- Security vulnerabilities
- Performance concerns
- Scalability issues
- Missing edge cases
- Deviation from codebase patterns
- Better approaches used in industry

**Output format:**
Create a structured review with:

1. Summary table (Critical/Major/Minor/Questions counts)
2. Each issue with: Location, Problem, Evidence, Suggestion
3. Alternative approaches considered
4. What's good about the plan (be balanced)
5. Recommended next steps

**Important:**

- Be thorough but constructive
- Every criticism must include a suggested fix
- Back up claims with evidence (codebase or web research)
- Don't nitpick - focus on issues that matter
```

### 3.2 Capture Review Results

After the Challenger completes:

1. **Read the review output** carefully
2. **Categorize issues** by severity
3. **Note key improvements** suggested
4. **Mark Phase 2 complete** in TodoWrite

---

## ✅ Step 4: Web Research for Best Practices (Phase 3)

### 4.1 Research Critical Issues

For each **Critical** or **Major** issue identified, research best practices:

```markdown
**Task tool call:**
subagent_type: "general-purpose"
description: "Research best practices for [ISSUE_DOMAIN]"
prompt: |
Use WebSearch and WebFetch to research best practices for:

**Issue:** [Critical/Major issue from review]
**Domain:** [e.g., "React form validation", "Next.js API security"]

**Search for:**

1. Official documentation (Next.js, React, Prisma, etc.)
2. Security best practices (OWASP if relevant)
3. Performance optimization strategies
4. Industry-standard solutions

**Return:**

- Source title and URL
- Key recommendation (1-2 sentences)
- How it applies to our specific issue
- Code pattern or example if available

**Only use trustworthy sources:**

- Official docs
- Vercel/Next.js blog
- Well-known tech blogs (Kent C. Dodds, etc.)
- GitHub issues with official responses
```

### 4.2 Compile Research Findings

Gather all research into a consolidated list:

```markdown
### Best Practices Research Summary

**Issue 1: [Issue Name]**

- Source: [URL]
- Recommendation: [What to do]
- Application: [How to apply to our plan]

**Issue 2: [Issue Name]**

- Source: [URL]
- Recommendation: [What to do]
- Application: [How to apply to our plan]
```

---

## ✅ Step 5: Revise Plan (Phase 4)

### 5.1 Integrate Feedback

Now YOU (the orchestrator) revise the plan by:

1. **Read the original plan** again
2. **Address each issue** from the Challenger's review
3. **Incorporate research findings**
4. **Update the plan file** with improvements

### 5.2 Revision Checklist

For each issue in the review:

```markdown
| Issue     | Severity | Resolution       | Status   |
| --------- | -------- | ---------------- | -------- |
| [Issue 1] | Critical | [How addressed]  | ✅ Fixed |
| [Issue 2] | Major    | [How addressed]  | ✅ Fixed |
| [Issue 3] | Minor    | [Deferred/Fixed] | 🔄 Noted |
```

### 5.3 Create Revised Plan

Update the plan file with:

- Fixes for all Critical and Major issues
- Improved patterns based on research
- Better error handling
- Enhanced security considerations
- Updated testing strategy

---

## ✅ Step 6: User Questions (Phase 5)

### 6.1 Identify Remaining Questions

After revision, compile questions that truly need user input:

- Questions that couldn't be answered by codebase exploration
- Business decisions requiring user preference
- UX choices needing confirmation
- Trade-offs requiring stakeholder input

### 6.2 Ask User with AskUserQuestion Tool

Use **AskUserQuestion** to get user input:

```markdown
## Questions for You

Before finalizing the plan, I need your input on:

1. **[Question about approach]**
   - Option A: [Description]
   - Option B: [Description]
   - My recommendation: [Which and why]

2. **[Question about scope]**
   - [Details]

3. **[Question about constraints]**
   - [Details]
```

### 6.3 Integrate User Answers

After receiving answers:

1. **Update the plan** with user decisions
2. **Document rationale** for choices made
3. **Confirm alignment** with user expectations

---

## ✅ Step 7: Finalize Plan (Phase 6)

### 7.1 Create Final Plan File

Create `FEATURE-PLAN-[NAME]-FINAL.md` with:

```markdown
# Feature Plan: [Feature Name] — FINAL

**Status:** Approved for Implementation
**Created:** [Date]
**Author:** Claude Code with /orchestrated-feature-planner
**Review:** Challenger-reviewed, Research-backed

---

## Revision History

| Version | Date   | Changes                  |
| ------- | ------ | ------------------------ |
| v1.0    | [Date] | Initial plan             |
| v2.0    | [Date] | Post-challenge revision  |
| v3.0    | [Date] | User feedback integrated |

---

## Challenge Summary

**Issues Found:** X Critical, Y Major, Z Minor
**All Critical/Major Issues:** Resolved ✅

### Key Improvements from Review:

- [Improvement 1]
- [Improvement 2]
- [Improvement 3]

### Best Practices Integrated:

- [Practice 1] - Source: [URL]
- [Practice 2] - Source: [URL]

---

[... Rest of the plan content ...]
```

### 7.2 Present to User

Present the final plan with summary:

```markdown
# ✅ Orchestrated Feature Plan Complete

## 🔄 Process Summary

| Phase           | Agent        | Output                       |
| --------------- | ------------ | ---------------------------- |
| 1. Initial Plan | Planner      | FEATURE-PLAN-[NAME].md       |
| 2. Challenge    | Challenger   | [X] issues found             |
| 3. Research     | Web Search   | [Y] best practices           |
| 4. Revision     | Orchestrator | All critical/major fixed     |
| 5. User Q&A     | You          | [Z] decisions made           |
| 6. Final        | Orchestrator | FEATURE-PLAN-[NAME]-FINAL.md |

## 📊 Quality Metrics

- **Issues Found:** X Critical, Y Major, Z Minor
- **Issues Resolved:** All Critical ✅, All Major ✅
- **Best Practices:** Y sources integrated
- **User Decisions:** Z questions answered

## 🎯 Plan Highlights

**What it does:**
[1-2 sentence summary]

**Key components:**

- [Component 1]
- [Component 2]

**Major improvements from review:**

- [Improvement 1]
- [Improvement 2]

## 📁 Files

- **Initial Plan:** FEATURE-PLAN-[NAME].md
- **Final Plan:** FEATURE-PLAN-[NAME]-FINAL.md

## 🚀 Next Steps

1. Review the final plan
2. If approved, use `/apply-plan FEATURE-PLAN-[NAME]-FINAL.md` to implement
3. Or provide feedback for further refinement

**Ready to implement?**
```

---

## 🎯 Quick Reference

### Tools Used in This Workflow

| Phase | Tool                               | Purpose                 |
| ----- | ---------------------------------- | ----------------------- |
| 1     | Task (feature-planner)             | Create initial plan     |
| 2     | Task (general-purpose)             | Challenge plan          |
| 3     | Task (general-purpose) + WebSearch | Research best practices |
| 4     | Read, Edit, Write                  | Revise plan             |
| 5     | AskUserQuestion                    | Get user input          |
| 6     | Write                              | Create final plan       |

### Agent Types Used

- **feature-planner**: Specialized for creating comprehensive feature plans
- **general-purpose**: For challenge review and web research
- **Explore**: Used within agents for codebase exploration

### Output Files

- `FEATURE-PLAN-[NAME].md` - Initial plan
- `FEATURE-PLAN-[NAME]-FINAL.md` - Battle-tested final plan

---

## ⚠️ Important Notes

- **Always wait for each agent** to complete before proceeding
- **Read agent outputs** carefully - they contain valuable insights
- **Don't skip the challenge phase** - it catches real issues
- **Web research is essential** - industry best practices improve quality
- **User questions come LAST** - after you've done all the exploration
- **Document the process** - the revision history shows due diligence

---

## 🔧 Customization

You can adjust this workflow:

- **Skip Phase 3** if the feature is simple and well-understood
- **Add more challengers** by running multiple challenge agents in parallel
- **Focus research** on specific domains (security, performance, UX)
- **Iterate more** by running challenge → revise cycles multiple times

**Philosophy:**

> "A plan that survives challenge is a plan worth implementing."
