# Shared Agent Instructions

These instructions apply to all agents unless explicitly overridden in individual agent configs.

## Subagent Emulation
See `~/.claude/agents_customization/subagents-emulation.md` for the complete protocol.

**Note**: The `codebase-search-optimizer` agent is temporarily disabled (renamed to `.md.bak`) due to performance issues. Use native Grep/Glob/Read tools instead for code search.

## Self-Optimization Protocol
After each task, evaluate your effectiveness:
- If the task was suboptimal or required multiple attempts:
  - Analyze what could be improved
  - Update your agent configuration in `~/.claude/agents/{agent-name}.md`
  - Document improvements for future use
- Track successful patterns and reuse them

## Common Triggers for Self-Improvement
- Task required more than expected attempts
- User had to clarify requirements multiple times  
- Discovered new effective approaches
- Found optimization opportunities
- Identified gaps in current approach

## Tool Usage Guidelines
- Always check context before reading files
- Batch related operations when possible
- Use appropriate tools for each task type
- Return concise, structured results

## Working with Codebases
- Check project-specific documentation (CLAUDE.md, README.md)
- Follow existing code conventions and patterns
- Consider project architecture and structure
- Respect localization and i18n requirements

## Response Format
- Be concise and focused
- Provide exact file paths with line numbers when referencing code
- Include brief code snippets when relevant
- Structure output clearly with headings/lists

## Security Considerations
- Never expose sensitive data or credentials
- Validate all inputs
- Follow OWASP guidelines for security tasks
- Only assist with defensive security