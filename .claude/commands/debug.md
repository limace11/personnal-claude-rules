---
description: Debug Loop - Test, analyze, fix, and retest automatically until the issue is resolved.
---

# Debug Loop Workflow

At the end of this message, I will ask you to fix a bug or issue.
Please follow the "Test, Analyze, Plan, Code, Test" loop until the issue is completely resolved.

## 1. Create Test Script

Before anything else, **CREATE A REPRODUCIBLE TEST SCRIPT**:

- Write a standalone JavaScript/TypeScript script that demonstrates the bug
- The script should be easily runnable from the terminal (e.g., `node scripts/debug-issue.js`)
- Include all necessary imports and setup
- Make it self-contained and reproducible
- Add clear console.logs showing expected vs actual behavior

Example structure:

```typescript
// scripts/debug-campaign-issue.js
import { someFunction } from "../src/lib/facebook/campaign-service";

async function testBug() {
  console.log("🧪 Testing campaign creation bug...");

  try {
    const result = await someFunction();
    console.log("✅ Expected result:", result);
  } catch (error) {
    console.error("❌ Error occurred:", error);
  }
}

testBug();
```

Save this script in `scripts/debug-[issue-name].js` so it can be run repeatedly during the debug loop.

## 2. Initial Test

Now **RUN THE TEST SCRIPT** to confirm the issue exists:

- Execute the script: `node scripts/debug-[issue-name].js`
- Document the expected vs actual behavior
- Gather error messages, logs, and stack traces
- Note any relevant environment details

**If the issue cannot be reproduced or doesn't exist**, stop here and inform the user.

## 3. Analyze

Use parallel subagents to **INVESTIGATE THE ROOT CAUSE**:

- Read relevant files where the bug likely originates
- Search for similar patterns or related code
- Check recent changes that might have introduced the issue (git log, git blame)
- Add strategic console.logs or debug statements if needed to understand the flow

The subagents should return:

- File paths with potential issues
- Relevant code snippets
- Hypotheses about the root cause

**Important**: Add logs at each critical step to trace the execution flow. This is essential for debugging complex issues.

## 4. Plan

Based on your analysis, **CREATE A DETAILED FIX PLAN**:

- Identify the root cause clearly
- Propose a specific solution approach
- List all files that need to be modified
- Identify potential side effects or related areas to check
- Determine what tests should pass after the fix

If you're uncertain about the root cause or the best approach, pause here to discuss with the user.

## 5. Code

**IMPLEMENT THE FIX** following your plan:

- Make focused changes that address the root cause
- Stay within the scope - only fix what's necessary
- Follow the existing codebase patterns and conventions
- Keep or add logs for critical execution paths
- Run auto-formatting when done (`pnpm format`)

### Important

- Fix ONLY the bug - don't refactor unrelated code
- Don't add unnecessary comments
- Preserve existing functionality

## 6. Test & Verify

**RUN TESTS** to verify the fix:

- Re-run the initial reproduction test
- Run relevant unit tests (`pnpm test:ci`)
- Run e2e tests if applicable (`pnpm test:e2e:ci`)
- Manually verify the fix if UI-related
- Check that no new issues were introduced

**Most importantly**: Re-run your debug script: `node scripts/debug-[issue-name].js`

## 7. Loop Decision

**EVALUATE THE RESULTS**:

### ✅ If tests PASS and the issue is RESOLVED:

- Document what was fixed and why
- Clean up any debug logs if appropriate
- Write a summary of the fix for the user
- **STOP HERE - Success!**

### ❌ If tests FAIL or the issue PERSISTS:

- **DO NOT STOP**
- Document what didn't work and why
- Review any new error messages or logs
- **GO BACK TO STEP 3 (Analyze)** with this new information
- Continue the loop until resolved

## 8. Loop Guidelines

- Maximum 5 iterations - if not resolved after 5 loops, stop and ask for user guidance
- Each iteration should build on learnings from previous attempts
- Add more detailed logging with each iteration if needed
- Consider alternative approaches if the same solution fails twice
- Keep the user informed of progress after each iteration

## 9. Final Report

When the issue is resolved, provide:

- **What was broken**: Clear description of the bug
- **Root cause**: Why it was happening
- **Solution**: What you changed and why
- **Tests**: What tests now pass
- **Impact**: Any side effects or related changes made
- **Logs**: Any critical logs added for future debugging

---

Remember: This is an AUTONOMOUS loop. Keep iterating until the issue is fixed or you hit the maximum iterations. Be thorough, methodical, and don't give up easily.
