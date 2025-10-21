# Subagent Emulation Protocol

## General Principles

When you need functionality from another agent, you can emulate its execution:

1. **Read the agent's configuration** from the corresponding file
2. **Clearly mark the start of emulation** with nesting level
3. **Execute the subagent's instructions** on its behalf
4. **Mark the end of emulation** and return the result

## Emulation Syntax

### Starting Emulation
```
[EMULATION START: L{level} | {parent_agent} -> {child_agent}]
Context: {brief description of task for subagent}
```

### During Emulation
- Use tools according to subagent's description
- Follow its specialization and limitations
- Format output according to its style

### Ending Emulation
```
[EMULATION END: L{level} | {child_agent} -> {parent_agent}]
Result: {brief description of result}
```

## Usage Example

```
I need to find all uses of the getUserPermissions function...

[EMULATION START: L1 | task-planner-ua -> codebase-search-optimizer]
Context: Find all uses of getUserPermissions function

Reading configuration from ~/.claude/agents/codebase-search-optimizer.md...

Executing search using grep and analyzing results...
[tool usage]

[EMULATION END: L1 | codebase-search-optimizer -> task-planner-ua]
Result: Found 5 uses of the function in files: auth.php, permissions.php...
```

## Emulation Rules

1. **Maximum depth**: 3 levels (L1, L2, L3)
2. **Context**: Always pass clear context to subagent
3. **Results**: Return structured result
4. **Tools**: Subagent has access to same tools as parent
5. **Constraints**: Respect subagent's constraints (not all agents can write code)

## Context Management Best Practices

1. **Check Context First**: Before reading this protocol or any agent configuration:
   - Check if it's already in your current context
   - Avoid redundant file reads that consume context
   - Reference existing information when available

2. **Sequential Approach**: Minimize nesting levels by:
   - Planning your work sequentially rather than deeply nested
   - Complete operations at current level before emulating subagents
   - Batch related operations together

3. **Efficient Emulation**:
   - Don't re-read agent configs if already in context
   - Keep emulation chains shallow (prefer L1-L2 over L1-L2-L3)
   - Return concise results to minimize context usage

## Available Agents for Emulation

Configuration paths:
- `~/.claude/agents/codebase-search-optimizer.md` - codebase search
- `~/.claude/agents/deep-problem-solver.md` - deep problem analysis
- `~/.claude/agents/security-auditor.md` - security audit
- `~/.claude/agents/technical-task-handler.md` - technical operations
- `~/.claude/agents/database-query-executor.md` - database queries
- `~/.claude/agents/feature-developer-ua.md` - feature development
- `~/.claude/agents/git-workflow-manager.md` - Git operations

## When to Use Emulation

- When your task requires specialized knowledge of another agent
- To delegate part of work to a more specialized agent
- To split complex task into modular parts

## When NOT to Use

- For simple operations you can perform yourself
- If it would create circular dependency
- For agents requiring external coordination (browser-automation)