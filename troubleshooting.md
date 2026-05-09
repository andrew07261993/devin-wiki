# Troubleshooting Devin

---

## Common Issues

### Task Not Starting

**Symptoms**: Devin doesn't begin work on a task
**Possible Causes**:
- Unclear or ambiguous prompt
- Missing context or file access
- Integration connection issues

**Solutions**:
1. Rephrase the request with specific details
2. Verify repository/file access permissions
3. Check integration status in settings
4. Provide explicit file paths and requirements

---

### Incorrect Implementation

**Symptoms**: Devin's code doesn't match expectations
**Possible Causes**:
- Missing context about conventions
- Ambiguous requirements
- Incorrect assumptions

**Solutions**:
1. Provide examples of desired patterns
2. Add specific constraints and requirements
3. Point to reference implementations
4. Break task into smaller, clearer steps

---

### Task Timeout

**Symptoms**: Task stops before completion
**Possible Causes**:
- Task too large or complex
- Long-running operations
- Environment issues

**Solutions**:
1. Split task into smaller phases
2. Use checkpoints to save progress
3. Simplify the scope
4. Check environment logs for errors

---

### Test Failures

**Symptoms**: Devin's changes break existing tests
**Possible Causes**:
- Missing test context
- Unintended side effects
- Integration issues

**Solutions**:
1. Point Devin to test files
2. Request test run before completion
3. Specify which tests must pass
4. Ask for regression testing

---

### File Access Issues

**Symptoms**: Devin can't read or modify files
**Possible Causes**:
- Permission restrictions
- File locks
- Path errors

**Solutions**:
1. Verify repository permissions
2. Check file paths are correct
3. Ensure no other processes locking files
4. Reconnect integration if needed

---

## Debugging Approaches

### Ask for Explanation
```
Explain your approach and why you made these choices.
```

### Request Step-by-Step
```
Break down what you're doing at each step.
```

### Validate Assumptions
```
What assumptions are you making about [X]?
```

### Check Understanding
```
Repeat back what you understand the requirements to be.
```

---

## Recovery Strategies

### Revert Changes
If Devin made incorrect changes:
1. Use version control to revert
2. Restore from checkpoint if available
3. Clearly communicate what went wrong
4. Restart with refined prompt

### Pivot Approach
If current approach isn't working:
1. Stop and explain the issue
2. Provide alternative direction
3. Share additional context
4. Set new success criteria

---

## Performance Issues

### Slow Progress
**Causes**: Large codebase, complex task, context limits
**Solutions**:
- Narrow scope to specific files
- Provide summaries instead of full files
- Use incremental checkpoints

### Repetitive Mistakes
**Causes**: Misunderstood requirements, pattern mismatch
**Solutions**:
- Provide explicit examples
- Correct the pattern once, ask to apply everywhere
- Reference existing correct implementations

---

## Getting Help

### When to Escalate
- Persistent failures despite clarification
- Platform or integration issues
- Security concerns
- Data loss or corruption

### Support Channels
- Check platform documentation
- Review community forums/discord
- Contact support through official channels
- Check status pages for outages

---

## Prevention Checklist

Before starting complex tasks:
- [ ] Requirements are specific and measurable
- [ ] Context includes relevant files and conventions
- [ ] Success criteria are defined
- [ ] Boundaries are clear (what NOT to change)
- [ ] Checkpoints are planned for review
