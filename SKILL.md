---
name: task-clarifier
description: Use when user request is ambiguous, lacks clear goals, or needs requirements gathering. Conducts interactive multi-turn clarification through progressive questioning with multiple choice and custom input options. Essential before planning or building complex features.
categories: [planning, requirements, clarification]
tools: [AskUserQuestion]
---

# Task Clarifier — Interactive Requirements Gathering

Systematically clarify user intent, goals, and requirements through structured multi-turn conversations before planning or implementation. Uses progressive disclosure with multiple choice options and custom input fields.

## When to Use This Skill

**MANDATORY triggers** (always use):
- User request is vague or ambiguous ("make it better", "add a feature", "improve performance")
- Multiple valid interpretations exist
- Missing critical context (target users, constraints, success criteria)
- Complex feature requests without specifications
- User says "I'm not sure" or asks "what do you think?"

**OPTIONAL triggers** (use when beneficial):
- Large refactoring or architectural changes
- New feature development (>100 lines of code)
- User explicitly requests guidance or recommendations
- Task involves tradeoffs requiring user preference

**DO NOT use when**:
- Request is crystal clear with specific files, lines, and changes
- Trivial tasks (<10 lines, single file, obvious intent)
- User explicitly says "just do it" or "don't ask questions"

## Core Clarification Framework

### Phase 1: Initial Understanding (WHAT)

Ask foundational questions to understand the core request:

1. **Goal Identification**
   - What is the primary objective?
   - What problem does this solve?
   - What does success look like?

2. **Scope Definition**
   - What's included in this task?
   - What's explicitly out of scope?
   - Are there related tasks to consider?

3. **Context Gathering**
   - Who will use this?
   - When/where will it be used?
   - Why is this needed now?

### Phase 2: Requirements Specification (HOW)

Drill into implementation details:

1. **Functional Requirements**
   - What specific behaviors are needed?
   - What inputs/outputs are expected?
   - What edge cases must be handled?

2. **Non-Functional Requirements**
   - Performance expectations?
   - Security/privacy concerns?
   - Accessibility requirements?
   - Browser/platform compatibility?

3. **Constraints & Dependencies**
   - Technical limitations?
   - Existing code patterns to follow?
   - External dependencies or APIs?
   - Timeline or resource constraints?

### Phase 3: Validation & Prioritization (WHY)

Confirm understanding and prioritize:

1. **Assumption Validation**
   - Restate understanding in user's terms
   - Confirm critical decisions
   - Identify any remaining ambiguities

2. **Priority Ranking**
   - Must-have vs nice-to-have features
   - Phased delivery approach?
   - Quick win opportunities?

3. **Risk Assessment**
   - Potential blockers or challenges?
   - Areas needing research or exploration?
   - Breaking changes or migration needs?

## Question Patterns & Templates

### Pattern 1: Multiple Choice (Recommended)

Use when there are 2-5 clear options:

```
**Question**: What type of authentication do you need?

Options:
A) JWT tokens (stateless, scalable)
B) Session cookies (traditional, server-side)
C) OAuth 2.0 (third-party providers)
D) Custom solution (specify below)

[Type your choice: A/B/C/D or describe custom approach]
```

### Pattern 2: Ranked Priorities

Use for feature prioritization:

```
**Question**: Rank these requirements by importance (1=highest, 5=lowest):

___ Performance optimization
___ User experience improvements  
___ Security hardening
___ Test coverage
___ Documentation

[Enter your ranking, e.g., "3,1,2,5,4"]
```

### Pattern 3: Yes/No with Follow-up

Use for binary decisions with context:

```
**Question**: Should this feature work offline?

A) Yes — I'll ask about sync strategy next
B) No — Online-only is fine

[Your choice: A/B]
```

### Pattern 4: Open-Ended with Examples

Use when creativity or specifics are needed:

```
**Question**: Describe the ideal user workflow for this feature.

Example: "User clicks button → modal opens → fills form → sees confirmation"

[Describe your workflow]:
```

### Pattern 5: Constraint Discovery

Use to uncover hidden requirements:

```
**Question**: Are there any constraints I should know about?

Consider:
- Budget/timeline limits
- Technology restrictions
- Compliance requirements
- Team skill levels
- Legacy system compatibility

[List any constraints, or type "none"]:
```

## Multi-Turn Conversation Flow

### Flow Structure

```
┌─────────────────────────────────────┐
│  Phase 1: Initial Understanding    │
│  ├─ Goal (WHAT)                     │
│  ├─ Scope (BOUNDARIES)              │
│  └─ Context (WHO/WHEN/WHERE)        │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  Phase 2: Requirements Spec         │
│  ├─ Functional (BEHAVIORS)          │
│  ├─ Non-Functional (QUALITY)        │
│  └─ Constraints (LIMITS)            │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  Phase 3: Validation                │
│  ├─ Confirm Understanding           │
│  ├─ Prioritize Features             │
│  └─ Assess Risks                    │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│  Output: Clarified Requirements     │
│  → Ready for Planning/Building      │
└─────────────────────────────────────┘
```

### Progressive Disclosure Rules

1. **Start broad, then narrow**: Begin with high-level goals before diving into details
2. **One question at a time**: Never overwhelm with multiple questions simultaneously
3. **Build on previous answers**: Reference earlier responses to show continuity
4. **Skip obvious questions**: If context makes something clear, don't ask
5. **Offer escape hatch**: Always allow "skip" or "decide for me" options

## Implementation Workflow

### Step 1: Detect Ambiguity

Before asking questions, analyze the request for triggers:
- Vague verbs ("improve", "enhance", "fix")
- Missing specifics (no files, no metrics, no criteria)
- Multiple interpretations (could mean A or B or C)
- Complex scope (>3 subsystems affected)
- User uncertainty ("maybe", "I think", "not sure")

### Step 2: Select Question Strategy

Choose approach based on ambiguity type:

| Ambiguity Type | Strategy | Example |
|----------------|----------|---------|
| Missing goal | Open-ended | "What problem are you solving?" |
| Multiple options | Multiple choice | "Which approach: A, B, or C?" |
| Unclear scope | Boundary setting | "Should this include X?" |
| Technical details | Specification | "What's the expected input format?" |
| Priority conflict | Ranking | "Rank these by importance: ..." |

### Step 3: Ask Questions Sequentially

**CRITICAL**: Ask ONE question per turn, wait for response, then proceed.

```
Turn 1: Ask Question 1 → Wait for Answer 1
Turn 2: Acknowledge Answer 1 → Ask Question 2 → Wait for Answer 2  
Turn 3: Acknowledge Answer 2 → Ask Question 3 → Wait for Answer 3
...
Turn N: Summarize all answers → Confirm understanding → Proceed
```

### Step 4: Synthesize Requirements

After gathering answers, create a structured summary:

```markdown
## Clarified Requirements

### Goal
[Primary objective in one sentence]

### Scope
**In scope**: [List included items]
**Out of scope**: [List excluded items]

### Functional Requirements
1. [Requirement 1]
2. [Requirement 2]

### Non-Functional Requirements
- Performance: [Criteria]
- Security: [Criteria]
- Accessibility: [Criteria]

### Constraints
- [Constraint 1]
- [Constraint 2]

### Success Criteria
- [How to measure success]

### Risks & Unknowns
- [Potential issues to watch]

### Next Steps
1. [Immediate action]
2. [Follow-up action]
```

### Step 5: Confirm & Proceed

Present summary and get final confirmation:

```
**Clarification Complete**

I understand you want to: [restate goal]

Key decisions:
- [Decision 1]
- [Decision 2]
- [Decision 3]

Does this match your intent?
A) Yes, proceed with this plan
B) No, let me clarify [specify what]

[Your choice: A/B]
```

## Best Practices

### DO:
✅ Ask one question at a time
✅ Provide multiple choice options when possible
✅ Allow custom input for "other" scenarios
✅ Reference previous answers to show continuity
✅ Summarize understanding before proceeding
✅ Offer "skip" or "decide for me" options
✅ Use concrete examples to clarify abstract concepts
✅ Adapt questions based on previous responses
✅ Track conversation state across turns
✅ Confirm final understanding before building

### DON'T:
❌ Ask multiple questions simultaneously
❌ Ask questions with obvious answers
❌ Repeat questions already answered
❌ Use jargon without explanation
❌ Force users through unnecessary questions
❌ Proceed with ambiguity remaining
❌ Ignore user's explicit preferences
❌ Over-clarify trivial tasks
❌ Ask permission for standard practices
❌ Create analysis paralysis

## Integration with Planning & Building

### Before Planning (Prometheus/Metis)

Use task-clarifier to:
1. Resolve ambiguities in user request
2. Gather missing requirements
3. Establish success criteria
4. Identify constraints and dependencies

Output: **Clarified Requirements Document** → Feed to planning agent

### During Planning

If planner discovers ambiguities:
1. Pause planning
2. Invoke task-clarifier for specific questions
