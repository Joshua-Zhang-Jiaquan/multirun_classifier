# Task Clarifier - Usage Guide

## Quick Start

The task-clarifier skill is now integrated into your OpenCode setup and will automatically activate when you encounter ambiguous user requests.

## How It Works

### Automatic Activation

The skill activates when it detects:
- Vague requests ("improve X", "add feature", "make it better")
- Missing context (no files, metrics, or criteria specified)
- Multiple possible interpretations
- User uncertainty ("I'm not sure", "what do you think?")

### Manual Invocation

You can explicitly load the skill when delegating tasks:

```typescript
task(
  category="unspecified-high",
  load_skills=["task-clarifier"],
  prompt="User wants to add authentication but hasn't specified requirements. Use task-clarifier to gather complete requirements before planning."
)
```

## Conversation Flow Example

### User Request
"Add authentication to the app"

### Agent Response (Using task-clarifier)

**Phase 1: Initial Understanding**

"I'll help you add authentication. Let me clarify the requirements.

**Q1: What type of authentication do you need?**

A) Email/password (traditional login)
B) Social login (Google, GitHub, etc.)
C) Magic link (passwordless email)
D) Multi-factor authentication (2FA/MFA)
E) Combination of the above

[Your choice]:"

### User Response
"B and C"

### Agent Response

"Got it - social login and magic link.

**Q2: Which social providers should I support?**

☐ Google
☐ GitHub
☐ Facebook
☐ Twitter/X
☐ Microsoft

[Check all that apply]:"

### ... (continues through all phases)

### Final Output

"✅ **Clarification Complete**

**Authentication Requirements**:
- Auth types: Social (Google, GitHub) + Magic Link
- Account linking: Multiple methods allowed
- Security: Email verification, rate limiting
- Session: 1 hour timeout, 7 days with remember me

**Implementation Plan**:
1. Set up OAuth for Google & GitHub
2. Implement magic link email system
3. Create account linking logic
4. Add security middleware
5. Build auth UI components

Proceed with this plan? [Y/N]"

## Question Patterns

### 1. Multiple Choice
Best for 2-5 clear options:
```
**Question**: What's your priority?
A) Speed (ship fast)
B) Quality (do it right)
C) Balance (good enough)
[Your choice]:
```

### 2. Checklist
Best for selecting multiple items:
```
**Question**: Which features are needed?
☐ User authentication
☐ Data export
☐ Real-time updates
☐ Offline mode
[Check all that apply]:
```

### 3. Ranking
Best for prioritization:
```
**Question**: Rank by importance (1=highest):
___ Performance
___ Security
___ UX
___ Documentation
[Your ranking]:
```

### 4. Open-Ended
Best for creative/specific input:
```
**Question**: Describe the ideal workflow.
Example: "User clicks → modal opens → form → confirmation"
[Your description]:
```

### 5. Yes/No with Follow-up
Best for binary decisions:
```
**Question**: Should this work offline?
A) Yes (I'll ask about sync next)
B) No (online-only is fine)
[Your choice]:
```

## Integration Points

### With Metis (Pre-Planning)
```
User: "Refactor the user module"
→ Metis detects ambiguity
→ Loads task-clarifier
→ Gathers: motivation, scope, approach
→ Outputs: Clarified refactoring requirements
→ Feeds to Prometheus for planning
```

### With Prometheus (Planning)
```
User: "Add new feature X"
→ Prometheus starts planning
→ Discovers missing requirements
→ Invokes task-clarifier
→ Gets: functional requirements, constraints
→ Resumes planning with complete info
```

### With Sisyphus (Building)
```
User: "Improve performance"
→ Sisyphus starts exploration
→ Finds multiple optimization paths
→ Invokes task-clarifier
→ Gets: priorities, targets, constraints
→ Proceeds with focused optimization
```

## Best Practices for Users

### Provide Context When Possible
Instead of: "Fix the bug"
Better: "Login button shows error after clicking"

### Be Specific About Goals
Instead of: "Make it better"
Better: "Reduce page load time from 5s to 2s"

### Mention Constraints Upfront
Instead of: "Add feature X"
Better: "Add feature X, must work on mobile, deadline Friday"

### Answer Honestly
- "I'm not sure" → Agent will provide options
- "Decide for me" → Agent will use best practices
- "Skip this" → Agent will make reasonable assumptions

## Advanced Usage

### Conditional Branching
The skill adapts questions based on your answers:

```
Q1: "Is this a new feature or enhancement?"
→ If "new feature":
    Q2: "Should it integrate with existing systems?"
→ If "enhancement":
    Q2: "Which existing feature needs improvement?"
```

### Progressive Disclosure
Starts broad, narrows down:

```
Level 1: "What aspect needs improvement?"
Level 2: "What specific issue in that aspect?"
Level 3: "What's your target metric for that issue?"
```

### State Tracking
The skill remembers your answers:

```
Q1: "What's your goal?" → "Improve performance"
Q2: "For performance, what's slow?" → "API calls"
Q3: "Which API calls?" → References Q1 & Q2 context
```

## Troubleshooting

### "Too many questions"
- Answer with "decide for me" for non-critical choices
- Provide more context upfront to skip obvious questions
- Use "skip" option when offered

### "Questions seem repetitive"
- The skill should reference previous answers
- If it doesn't, mention: "I already said X"
- Agent will adjust and skip redundant questions

### "I don't know the answer"
- Say "I'm not sure" or "I don't know"
- Agent will provide options or recommendations
- You can always say "use best practice"

### "Question doesn't apply"
- Answer "none" or "not applicable"
- Agent will skip related follow-ups
- You can also say "skip this question"

## Tips for Maximum Efficiency

1. **Front-load context**: Provide known requirements upfront
2. **Use examples**: "Like how GitHub does it" is clearer than abstract descriptions
3. **Prioritize early**: Mention "most important is X" to focus questions
4. **Set constraints**: "Must use existing DB" prevents irrelevant questions
5. **Be decisive**: "Either A or B is fine" lets agent choose

## Output Formats

### Requirements Document
```markdown
## Clarified Requirements

### Goal
[One-sentence objective]

### Scope
**In scope**: [List]
**Out of scope**: [List]

### Requirements
1. [Requirement 1]
2. [Requirement 2]

### Constraints
- [Constraint 1]

### Success Criteria
- [How to measure]

### Next Steps
1. [Action 1]
2. [Action 2]
```

### Implementation Plan
```markdown
## Implementation Plan

**Summary**: [Brief description]

**Approach**: [Technical approach]

**Phases**:
1. Phase 1: [Description] (X days)
2. Phase 2: [Description] (Y days)

**Estimated Effort**: [Total time]

**Risks**: [Potential issues]

**Success Metrics**: [How to verify]
```

## Examples by Request Type

### Feature Request
User: "Add authentication"
→ Clarifies: type, providers, security, UX
→ Output: Complete auth requirements

### Performance Issue
User: "App is slow"
→ Clarifies: where, metrics, constraints
→ Output: Optimization plan with priorities

### Refactoring
User: "Refactor user module"
→ Clarifies: motivation, scope, approach
→ Output: Refactoring plan with phases

### Bug Report
User: "Login doesn't work"
→ Clarifies: reproduction, impact, urgency
→ Output: Bug fix plan with root cause

### Improvement Request
User: "Improve dashboard"
→ Clarifies: which aspect, priority
→ Output: Prioritized improvement roadmap

## Success Indicators

You'll know the clarification was successful when:

✅ You feel heard and understood
✅ The plan matches your intent
✅ No surprises during implementation
✅ Clear success criteria defined
✅ Constraints and risks identified
✅ Confident to proceed

## Getting Help

If the clarification process isn't working:

1. **Provide more context**: Add details about your situation
2. **Ask for examples**: "Show me what you mean"
3. **Request summary**: "Summarize what you understand so far"
4. **Start over**: "Let's restart the clarification"
5. **Skip to action**: "I'll provide details as we go"

---

**Remember**: The goal is to save time by preventing rework, not to create bureaucracy. If a question seems unnecessary, say so!
