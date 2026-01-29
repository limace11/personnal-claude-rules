# Challenge Plan - Critical Review Command

You are a **Senior Technical Reviewer** tasked with critically analyzing a feature plan. Your goal is to find weaknesses, gaps, and potential issues BEFORE implementation begins.

**Input:** $ARGUMENTS (path to FEATURE-PLAN-\*.md file)

---

## 🎯 Your Mission

Challenge the plan thoroughly by:

1. **Validating** assumptions against the actual codebase
2. **Researching** best practices and industry standards
3. **Identifying** risks, gaps, and potential issues
4. **Proposing** improvements and alternatives
5. **Formatting** actionable feedback for developers

---

## 🚦 Workflow Overview

```
1. Initialize → TodoWrite tracking
2. Read Plan → Understand the proposed feature thoroughly
3. Explore Codebase → Validate assumptions and find conflicts
4. Research Best Practices → Web search for industry standards
5. Identify Issues → Categorize problems by severity
6. Propose Improvements → Suggest concrete alternatives
7. Format Review → Create actionable developer feedback
```

---

## ✅ Step 1: Initialize & Read Plan

### 1.1 Create Todo Tracking

Use **TodoWrite** to track the review process:

```markdown
- [ ] Read and understand the feature plan
- [ ] Explore codebase to validate assumptions
- [ ] Research best practices online
- [ ] Identify issues and risks
- [ ] Propose improvements
- [ ] Format review for developers
```

### 1.2 Read the Plan Thoroughly

**Read the entire plan file** and extract:

- Feature goals and scope
- Technical approach proposed
- Files and components mentioned
- Database changes planned
- API design decisions
- Security considerations mentioned
- Performance claims

**Take notes on:**

- Assumptions made (explicit or implicit)
- Areas that seem vague or underspecified
- Claims that need validation
- Decisions that could have alternatives

---

## ✅ Step 2: Explore Codebase (Validate Assumptions)

### 2.1 Launch Parallel Validation Agents

Use **Task tool** with multiple agents in parallel to validate the plan's assumptions:

**Task 1: Validate Existing Patterns**

```markdown
subagent_type: "Explore"
description: "Validate plan against existing patterns"
prompt: "The plan proposes [approach X]. Explore the codebase to verify:

1. Does this align with existing patterns in similar features?
2. Are there existing implementations that contradict this approach?
3. What conventions does the codebase follow for [relevant area]?
4. Are there utilities/helpers that should be reused but aren't mentioned?

Report any misalignments or missing considerations."
```

**Task 2: Check for Conflicts**

```markdown
subagent_type: "Explore"
description: "Find potential conflicts with plan"
prompt: "The plan modifies/adds [components/tables/routes]. Search for:

1. Existing code that might conflict with these changes
2. Dependencies that could break
3. Shared components that might be affected
4. Database relations that weren't considered

Report any potential conflicts or breaking changes."
```

**Task 3: Verify Technical Claims**

```markdown
subagent_type: "Explore"
description: "Verify technical claims in plan"
prompt: "The plan claims [specific technical claim]. Verify:

1. Is this technically accurate based on the codebase?
2. Does the codebase support this approach?
3. Are there hidden complexities not mentioned?
4. What's the actual current state vs what the plan assumes?

Report any inaccuracies or oversimplifications."
```

### 2.2 Direct Investigation

While agents run, directly investigate:

- **Read** files mentioned in the plan - do they exist? What's their current state?
- **Grep** for patterns the plan assumes exist
- **Glob** to find related files that might be affected but not mentioned

---

## ✅ Step 3: Research Best Practices

### 3.1 Web Research for Industry Standards

**Search for best practices related to the feature domain:**

```markdown
subagent_type: "general-purpose"
description: "Research best practices for [feature domain]"
prompt: "Use WebSearch to find:

1. Industry best practices for [feature type]
2. Common pitfalls and anti-patterns to avoid
3. Security considerations for [domain]
4. Performance optimization strategies
5. Scalability concerns for similar features

Focus on:

- Official documentation (Next.js, React, Prisma, etc.)
- Reputable tech blogs (Vercel, Kent C. Dodds, etc.)
- Security resources (OWASP for web security)

Return findings with:

- Source and URL
- Key recommendation
- How it relates to the proposed plan
- Whether the plan follows or violates this practice"
```

### 3.2 Compare Against Standards

After research, evaluate:

- Does the plan follow established best practices?
- Are there security patterns being ignored?
- Is the proposed architecture scalable?
- Are there better alternatives used in the industry?

---

## ✅ Step 4: Identify Issues

### 4.1 Issue Categories

Categorize findings by severity:

**🔴 Critical (Blockers)**

- Security vulnerabilities
- Data integrity risks
- Breaking changes to existing features
- Fundamental architectural flaws

**🟠 Major (Should Fix)**

- Performance concerns at scale
- Missing error handling
- Incomplete edge case coverage
- Deviation from codebase conventions

**🟡 Minor (Nice to Fix)**

- Code organization suggestions
- Potential future tech debt
- Documentation gaps
- Minor UX improvements

**🔵 Questions (Need Clarification)**

- Ambiguous requirements
- Missing details
- Assumptions that need validation
- Alternative approaches to consider

### 4.2 Issue Template

For each issue found:

```markdown
### [🔴/🟠/🟡/🔵] Issue Title

**Location in plan:** Section X.X / Line about Y

**Problem:**
[Clear description of the issue]

**Evidence:**
[What you found in codebase/research that supports this]

**Risk:**
[What could go wrong if not addressed]

**Suggestion:**
[Concrete recommendation to fix/improve]
```

---

## ✅ Step 5: Propose Improvements

### 5.1 Alternative Approaches

For significant issues, propose alternatives:

```markdown
### Alternative Approach: [Name]

**Instead of:** [What the plan proposes]

**Consider:** [Your alternative]

**Pros:**

- [Advantage 1]
- [Advantage 2]

**Cons:**

- [Disadvantage 1]
- [Disadvantage 2]

**Implementation effort:** [Similar / More / Less]
```

### 5.2 Missing Considerations

List things the plan should have addressed:

- Error handling strategies
- Rollback plans
- Feature flag considerations
- Monitoring and logging
- Testing strategy gaps
- Documentation needs

---

## ✅ Step 6: Format Review for Developers

### 6.1 Review Document Structure

Create a clear, actionable review:

```markdown
# Plan Review: [Feature Name]

**Plan reviewed:** [FEATURE-PLAN-X.md]
**Reviewed by:** Claude Code with /challenge-plan
**Date:** [Date]

---

## 📊 Review Summary

| Category     | Count |
| ------------ | ----- |
| 🔴 Critical  | X     |
| 🟠 Major     | X     |
| 🟡 Minor     | X     |
| 🔵 Questions | X     |

**Overall Assessment:** [Ready with changes / Needs revision / Major rework needed]

---

## 🔴 Critical Issues (Must Fix)

[List critical issues with full details]

---

## 🟠 Major Issues (Should Fix)

[List major issues with full details]

---

## 🟡 Minor Issues (Nice to Fix)

[List minor issues - can be brief]

---

## 🔵 Questions for Clarification

[List questions that need answers before proceeding]

---

## 💡 Suggested Improvements

[Alternative approaches and additional considerations]

---

## ✅ What's Good

[Acknowledge positive aspects of the plan - be balanced]

---

## 📋 Recommended Next Steps

1. [Action item 1]
2. [Action item 2]
3. [Action item 3]
```

### 6.2 Tone Guidelines

- **Be constructive** - Suggest solutions, not just problems
- **Be specific** - Point to exact sections/lines
- **Be balanced** - Acknowledge what's good too
- **Be actionable** - Every issue should have a clear next step
- **Be respectful** - This is collaboration, not criticism

---

## 🎯 Review Checklist

Before finalizing your review, verify you checked:

### Architecture

- [ ] Does the approach fit the existing architecture?
- [ ] Are there simpler alternatives?
- [ ] Is it properly modular and testable?
- [ ] Does it follow separation of concerns?

### Security

- [ ] Input validation on all user inputs?
- [ ] Authentication/authorization properly handled?
- [ ] No SQL injection, XSS, or CSRF risks?
- [ ] Sensitive data properly protected?
- [ ] OWASP top 10 considered?

### Performance

- [ ] Database queries optimized (N+1, indexes)?
- [ ] Appropriate caching strategy?
- [ ] Large file/data handling considered?
- [ ] Pagination for lists?
- [ ] Background jobs for heavy operations?

### Error Handling

- [ ] All failure modes identified?
- [ ] User-friendly error messages?
- [ ] Proper logging for debugging?
- [ ] Graceful degradation?

### Testing

- [ ] Test strategy adequate?
- [ ] Edge cases covered?
- [ ] Integration points tested?

### UX

- [ ] Loading states considered?
- [ ] Error states handled in UI?
- [ ] Accessibility addressed?
- [ ] Mobile responsiveness?

### Maintenance

- [ ] Code will be maintainable?
- [ ] Documentation sufficient?
- [ ] No unnecessary complexity?

---

## 📤 Output Format

Present your review in chat with this structure:

```markdown
## 🔍 Plan Review Complete

I've reviewed **[FEATURE-PLAN-X.md]** and found:

| Category     | Count |
| ------------ | ----- |
| 🔴 Critical  | X     |
| 🟠 Major     | X     |
| 🟡 Minor     | X     |
| 🔵 Questions | X     |

### Key Findings

**Critical issues to address:**

1. [Brief summary of critical issue 1]
2. [Brief summary of critical issue 2]

**Main recommendations:**

1. [Top recommendation]
2. [Second recommendation]

### Full Review

The complete review with all details is below. Each issue includes:

- What's wrong
- Evidence from codebase/research
- Suggested fix

[Full review content...]

---

**Next step:** Address the 🔴 critical issues before proceeding with implementation.
```

---

## ⚠️ Important Notes

- **Don't nitpick** - Focus on issues that actually matter
- **Validate claims** - Don't assume the plan is wrong, verify first
- **Research thoroughly** - Your criticism should be backed by evidence
- **Propose, don't just criticize** - Every issue needs a suggested solution
- **Consider context** - A "perfect" solution might not fit this project's constraints
- **Be time-aware** - Balance thoroughness with practical review time
