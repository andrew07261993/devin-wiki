# Best Practices for Working with Devin

---

## Writing Effective Prompts

### Structure Your Request
```
Context: [Background information]
Task: [What needs to be done]
Requirements: [Specific constraints or criteria]
Files: [Relevant files to focus on]
Success Criteria: [How to verify completion]
```

### Example
```
Context: We have a Node.js API with user authentication
Task: Add rate limiting to all public endpoints
Requirements:
- Limit to 100 requests per minute per IP
- Return 429 status when exceeded
- Include retry-after header
Files: src/routes/*.js, src/middleware/
Success Criteria: All public endpoints return 429 when limit exceeded
```

---

## Providing Context

### Essential Context
- **Project structure**: How the codebase is organized
- **Tech stack**: Languages, frameworks, databases
- **Conventions**: Coding style, naming patterns
- **Constraints**: What shouldn't be changed

### How to Share
- Point to specific files: "See src/utils/helpers.js for existing patterns"
- Reference documentation: "Follow the patterns in docs/api-guide.md"
- Define boundaries: "Only modify files in the components/ directory"

---

## Iterative Collaboration

### Checkpoint Reviews
1. Review Devin's plan before execution
2. Check progress at natural stopping points
3. Provide feedback on partial implementations
4. Approve or request changes before completion

### Feedback Patterns
- **Specific**: "Line 45 should use async/await instead of .then()"
- **Constructive**: "This works, but let's add error handling"
- **Clarifying**: "I meant X, not Y - here's an example"

---

## Task Scope

### Good Tasks for Devin
- Well-defined features with clear requirements
- Bug fixes with reproducible steps
- Refactoring with specific goals
- Documentation writing
- Test generation
- Code migration

### Tasks Requiring More Guidance
- Architectural decisions with trade-offs
- Open-ended design work
- Tasks requiring domain expertise
- Changes with unclear requirements

---

## Security Considerations

### Secrets Management
- Never hardcode API keys or credentials
- Use environment variables
- Reference secrets through secure integrations

### Access Control
- Limit Devin's access to necessary repositories
- Review changes before merging to production
- Use branch protection rules

---

## Quality Assurance

### Before Accepting Work
- [ ] Code follows project conventions
- [ ] Tests pass (existing and new, or both)
- [ ] No unintended side effects
- [ ] Documentation updated if needed
- [ ] Security considerations addressed

### Validation Steps
1. Review the diff
2. Run tests locally if possible
3. Check for edge cases
4. Verify integration points

---

## Common Patterns

| Pattern | When to Use |
|---------|-------------|
| Single-shot | Clear, simple task with obvious solution |
| Iterative | Complex task requiring multiple refinements |
| Exploratory | "Investigate and propose solutions" |
| Guided | Step-by-step instructions for sensitive changes |
