# Frequently Asked Questions

---

## General

### What is Devin?
Devin is an autonomous AI software engineer developed by Cognition AI. It can independently plan, execute, and complete software engineering tasks.

### How is Devin different from other AI coding assistants?
Devin operates autonomously - it can execute tasks end-to-end without constant human input, run commands, browse documentation, debug issues, and deploy code.

### Is Devin a replacement for human engineers?
No. Devin is a tool that augments human engineers, handling well-defined tasks while humans focus on architecture, design, strategy, and review.

---

## Getting Started

### How do I access Devin?
Access is provided through Cognition AI's platform. Check the official website for availability and signup.

### What can Devin access?
Devin can access:
- Connected repositories (GitHub, GitLab)
- Documentation and web resources
- Environment variables and secrets (with proper configuration)
- Cloud services and deployment targets

### How do I start a task?
Provide a clear prompt describing what you need, along with relevant context about files, requirements, and constraints.

---

## Usage

### What tasks is Devin good at?
- Implementing well-defined features
- Bug fixing with clear reproduction steps
- Writing tests
- Refactoring with specific goals
- Documentation
- Code migration and upgrades

### What tasks does Devin struggle with?
- Open-ended design decisions
- Tasks requiring deep domain expertise
- Ambiguous requirements
- Novel architectural decisions

### How long does a task take?
Depends on complexity. Simple tasks: minutes. Complex features: hours. Long-running tasks can be split into checkpoints.

---

## Best Practices

### How do I write good prompts?
- Be specific about requirements
- Provide context (files, conventions, constraints)
- Define success criteria
- Set boundaries (what NOT to change)

### Should I review Devin's work?
Always. Devin produces code that should be reviewed before merging, especially for production systems.

### Can I stop Devin mid-task?
Yes. You can cancel sessions or provide feedback at checkpoints to adjust direction.

---

## Technical

### What languages does Devin support?
Major languages including Python, JavaScript/TypeScript, Java, Go, Rust, C/C++, Ruby, PHP, Swift, Kotlin, and more.

### Can Devin access my production environment?
Only if explicitly configured. Devin typically works in development/staging environments unless authorized for production.

### Does Devin learn from my codebase?
Devin uses context from your codebase during sessions but doesn't persistently train on your code.

### What happens if Devin makes a mistake?
Use checkpoints to revert changes. Provide feedback to correct the approach. All changes go through version control.

---

## Security & Privacy

### Is my code secure?
Devin operates within security boundaries:
- Sandbox environments
- Access controls
- Audit logging
- No persistent training on your code

### Can Devin access secrets?
Only through secure integrations. Never hardcode secrets - use environment variables and secret management.

### Who owns the code Devin writes?
You own all code produced by Devin in your projects, subject to your agreement with Cognition AI.

---

## Troubleshooting

### Why isn't Devin starting my task?
Check for:
- Unclear prompt
- Missing permissions
- Integration issues

### Why is Devin slow?
Large codebases, complex tasks, or context-heavy operations may take longer. Narrow scope for faster results.

### How do I fix incorrect implementations?
1. Explain what's wrong
2. Provide examples of correct behavior
3. Point to reference implementations
4. Use checkpoints to preserve good work

---

## Pricing & Access

### How much does Devin cost?
Check Cognition AI's official pricing page for current plans and tiers.

### Is there a free tier?
Availability varies. Check official sources for current offerings.

### How do I get enterprise access?
Contact Cognition AI directly for enterprise licensing and custom deployments.

---

## Comparison

### Devin vs. GitHub Copilot
- **Copilot**: Real-time code suggestions in IDE
- **Devin**: Autonomous task execution, end-to-end

### Devin vs. ChatGPT/Claude
- **LLMs**: Conversational assistance, code generation
- **Devin**: Can execute commands, run tests, deploy, work autonomously

### Devin vs. Human Engineers
- **Devin**: Fast, consistent, available 24/7, follows patterns
- **Humans**: Creative judgment, strategic thinking, domain expertise, accountability

---

_Still have questions? Check the [official documentation](https://docs.cognition.ai/) or community resources._
