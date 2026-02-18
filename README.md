# Task Clarifier - Interactive Requirements Gathering for OpenCode

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/Joshua-Zhang-Jiaquan/multirun_classifier)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![OpenCode](https://img.shields.io/badge/OpenCode-Skill-orange.svg)](https://opencode.ai)

A comprehensive interactive task clarification system for OpenCode that uses multi-turn conversations to gather requirements before planning and building.

## 🎯 Overview

Task Clarifier helps AI agents systematically clarify ambiguous user requests through structured, multi-turn conversations. It uses progressive disclosure, multiple choice questions, and custom input options to efficiently gather comprehensive requirements.

### The Problem

Users often make vague requests like:
- "Add authentication to the app"
- "The app is slow, make it faster"
- "Improve the dashboard"
- "Refactor the user module"

Without clarification, these lead to:
- ❌ Misunderstood requirements
- ❌ Wasted implementation effort
- ❌ Multiple revision cycles
- ❌ User frustration

### The Solution

Task Clarifier provides:
- ✅ Systematic 3-phase clarification framework
- ✅ 5 question types (multiple choice, checklist, ranking, open-ended, yes/no)
- ✅ Progressive disclosure (start broad, narrow down)
- ✅ Conditional branching (adapt based on answers)
- ✅ State management across turns
- ✅ Structured requirements output

## 🚀 Quick Start

### Installation

1. **Clone the repository**:
   ```bash
   cd ~/.agents
   git clone https://github.com/Joshua-Zhang-Jiaquan/multirun_classifier.git task-clarifier
   ```

2. **Add to OpenCode configuration**:
   Edit `~/.config/opencode/oh-my-opencode.json`:
   ```json
   {
     "skills": {
       "paths": ["~/.agents"],
       "skills": ["task-clarifier", ...],
       "autoLoad": true
     }
   }
   ```

3. **Restart OpenCode**:
   ```bash
   opencode
   ```

### Usage

The skill automatically activates when it detects ambiguous requests:

```
User: "Add authentication to the app"

Agent: I'll help you add authentication. Let me clarify the requirements.

Q1: What type of authentication do you need?
A) Email/password (traditional login)
B) Social login (Google, GitHub, etc.)
C) Magic link (passwordless email)
D) Multi-factor authentication (2FA/MFA)
E) Combination of the above

[Your choice]:
```

## 📋 Features

### Three-Phase Clarification Framework

**Phase 1: Initial Understanding (WHAT)**
- Goal identification
- Scope definition
- Context gathering (who, when, where, why)

**Phase 2: Requirements Specification (HOW)**
- Functional requirements
- Non-functional requirements (performance, security, accessibility)
- Constraints and dependencies

**Phase 3: Validation & Prioritization (WHY)**
- Assumption validation
- Priority ranking
- Risk assessment

### Five Question Types

1. **Multiple Choice**: 2-5 clear options with custom input
   ```
   Q: What's your priority?
   A) Speed (ship fast)
   B) Quality (do it right)
   C) Balance (good enough)
   [Your choice]:
   ```

2. **Checklist**: Select all that apply
   ```
   Q: Which features are needed?
   ☐ User authentication
   ☐ Data export
   ☐ Real-time updates
   ☐ Offline mode
   [Check all that apply]:
   ```

3. **Ranking**: Prioritize by importance
   ```
   Q: Rank by importance (1=highest):
   ___ Performance
   ___ Security
   ___ UX
   ___ Documentation
   [Your ranking]:
   ```

4. **Open-Ended**: Free text with examples
   ```
   Q: Describe the ideal workflow.
   Example: "User clicks → modal opens → form → confirmation"
   [Your description]:
   ```

5. **Yes/No with Follow-up**: Binary with conditional questions
   ```
   Q: Should this work offline?
   A) Yes (I'll ask about sync next)
   B) No (online-only is fine)
   [Your choice]:
   ```

### Key Capabilities

- **Progressive Disclosure**: Start with high-level questions, progressively drill down
- **Conditional Branching**: Questions adapt based on previous answers
- **State Management**: Track conversation across multiple turns
- **Context Preservation**: Reference previous answers to show continuity
- **Structured Output**: Generate comprehensive requirements documents
- **Agent Integration**: Works with Metis, Prometheus, Sisyphus, Hephaestus

## 📖 Documentation

- **[SKILL.md](SKILL.md)** - Complete skill documentation (348 lines)
- **[USAGE_GUIDE.md](USAGE_GUIDE.md)** - Comprehensive usage patterns
- **[INSTALLATION.md](INSTALLATION.md)** - Setup and integration guide
- **[TEST_SCENARIOS.md](TEST_SCENARIOS.md)** - Test cases and verification
- **[SUMMARY.md](SUMMARY.md)** - Project overview and features
- **[COMPLETION_REPORT.md](COMPLETION_REPORT.md)** - Final project report

## 🎓 Examples

### Example 1: Vague Feature Request

**User**: "Add authentication"

**Clarification Flow**:
1. What type? → Social + Magic link
2. Which providers? → Google, GitHub
3. Account linking? → Yes, multiple methods
4. Security? → Email verification, rate limiting
5. Session management? → 1hr timeout, 7 days remember me

**Output**: Complete authentication requirements document

### Example 2: Performance Issue

**User**: "The app is slow"

**Clarification Flow**:
1. Where? → Page load + API calls
2. Current vs target? → 8s→3s, 3000ms→500ms
3. Root causes? → DB queries, no caching
4. Constraints? → Maintain API contract, no schema changes
5. Priorities? → Dashboard API (1), Page load (2), Analytics (3)

**Output**: Phased optimization plan with metrics

### Example 3: Refactoring Request

**User**: "Refactor the user module"

**Clarification Flow**:
1. Why? → Hard to maintain + adding features
2. What features? → Roles, permissions, teams
3. Issues? → Monolithic, tight coupling, no tests
4. Architecture? → Feature-based modules (recommended)
5. Breaking changes? → Internal only, external API stable

**Output**: Structured refactoring plan with phases

## 🔗 Integration

### With Metis (Pre-Planning)
```
User request → Metis detects ambiguity → Loads task-clarifier
→ Gathers requirements → Outputs clarified spec
→ Feeds to Prometheus for planning
```

### With Prometheus (Planning)
```
Prometheus planning → Discovers missing info
→ Invokes task-clarifier → Gets requirements
→ Resumes planning with complete context
```

### With Sisyphus (Building)
```
Sisyphus building → Encounters ambiguity
→ Invokes task-clarifier → Gets decision
→ Proceeds with clarified direction
```

## 📊 Success Metrics

Track clarification effectiveness:

- **Clarity Score**: 80%+ requirements fully specified
- **Question Efficiency**: <10 questions per session
- **User Satisfaction**: User feels heard and understood
- **Implementation Success**: Clarification prevents rework
- **Time Saved**: Rework avoided vs clarification time

## 🎯 When to Use

### MANDATORY Triggers (Always Use)
- User request is vague or ambiguous
- Multiple valid interpretations exist
- Missing critical context (users, constraints, success criteria)
- Complex feature requests without specifications
- User expresses uncertainty ("I'm not sure", "what do you think?")

### OPTIONAL Triggers (Use When Beneficial)
- Large refactoring or architectural changes
- New feature development (>100 lines of code)
- User explicitly requests guidance
- Task involves tradeoffs requiring user preference

### DO NOT Use When
- Request is crystal clear with specific files, lines, and changes
- Trivial tasks (<10 lines, single file, obvious intent)
- User explicitly says "just do it" or "don't ask questions"

## 🛠️ Configuration

### Skill Metadata

```json
{
  "name": "task-clarifier",
  "version": "1.0.0",
  "description": "Interactive multi-turn task clarification system",
  "categories": ["planning", "requirements", "clarification", "interactive"],
  "tools": ["AskUserQuestion", "me
