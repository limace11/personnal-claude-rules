---
allowed-tools: Bash(pnpm :*), Bash(git :*), Bash(npx :*)
description: Automatically fix all linter, TypeScript, and build errors in this project using parallel sub-agents, then commit and push the changes.
---

# Auto-Fix and Push Workflow

Your objective is to automatically fix all TypeScript, ESLint, and build errors across the codebase using parallel sub-agents, then commit and push the changes for this project. But without building it !

## Phase 1: Initial Diagnosis

Run these commands to identify all issues:

```bash
pnpm format
pnpm lint
pnpm ts
```

Document all errors found in each category:

- Prettier formatting issues
- ESLint errors and warnings
- TypeScript type errors
- Build errors

## Phase 2: Fix All Errors with Sub-Agents

Carefully analyze and split the errors by "area" (defined by folder or feature), then run the **"Snipper"** agent for each area in parallel.

### Guidelines for Sub-Agents:

1. **Split errors by area/folder** to ensure agents work on different files
2. **Maximum 5 files per agent** to keep each agent focused
3. **Run agents in PARALLEL** by sending all Task tool calls in a single message
4. **Each agent should receive**:
   - Specific list of files to fix
   - Specific errors to address in each file
   - Clear instructions on what to fix

### Agent Description Format:

```
Auto-fix: src/features/campaign/file1.ts, src/features/ads/file2.tsx, src/lib/utils/file3.ts
```

Include the full list of file names in the description!

### Agent Prompt Format:

```
Fix the following errors:

src/features/campaign/file1.ts:
- TypeScript error: Type 'string' is not assignable to type 'number' (line 42)
- ESLint error: 'foo' is assigned a value but never used (line 15)

src/features/ads/file2.tsx:
- TypeScript error: Property 'bar' does not exist on type 'Props' (line 28)
- ESLint error: Missing return type on function (line 33)

src/lib/utils/file3.ts:
- Build error: Cannot find module './missing-import' (line 5)
```

### Important:

- You MUST use the Task tool with `subagent_type: "Snipper"` for fixes
- As the main agent, you should NOT update any files manually
- Launch all Snipper agents in parallel in a single message
- Wait for all agents to complete before proceeding

## Phase 3: Verify Fixes

After all sub-agents have completed, run the verification commands again:

```bash
pnpm lint
pnpm ts
```

### If errors remain:

- Go back to Phase 2 with the remaining errors
- Repeat until all errors are resolved

### If all checks pass:

- Proceed to Phase 4

## Phase 4: Commit and Push

Once all errors are fixed and all checks pass:

1. **Add all changes to staging**:

   ```bash
   git add .
   ```

2. **Review the diff** to understand what was fixed:

   ```bash
   git diff --cached
   ```

3. **Create a commit** following Commitizen conventions with a concise message that describes the fixes:
   - Use appropriate type: `fix`, `refactor`, `chore`, etc.
   - Keep the message concise (one line)
   - Example: `fix(lint): resolve all TypeScript and ESLint errors across codebase`

4. **Push to remote**:
   ```bash
   git push
   ```

## Success Criteria

The workflow is complete when:

- ✅ All Prettier formatting is applied
- ✅ All ESLint errors and warnings are resolved
- ✅ All TypeScript errors are fixed
- ✅ Changes are committed with a proper message
- ✅ Changes are pushed to remote

## Important Notes

- **Use parallel sub-agents** - Never fix files manually as the main agent
- **Verify after each round** - Run lint/ts checks after sub-agents complete
- **Commit only when clean** - Only commit when ALL checks pass
- **Follow conventions** - Use Commitizen format for commit messages
- **Be thorough** - Don't skip any errors, fix them all
