# Task Clarifier - Test Scenarios

## Quick Test Cases

Use these scenarios to verify the skill is working correctly.

### Test 1: Vague Feature Request
**Input**: "Add authentication"
**Expected**: Agent asks about auth type, providers, security requirements
**Success**: Generates complete auth requirements document

### Test 2: Performance Issue
**Input**: "The app is slow"
**Expected**: Agent asks where, current/target metrics, constraints
**Success**: Creates optimization plan with priorities

### Test 3: Refactoring Request
**Input**: "Refactor the user module"
**Expected**: Agent asks why, scope, approach, breaking changes
**Success**: Produces structured refactoring plan

### Test 4: Ambiguous Improvement
**Input**: "Improve the dashboard"
**Expected**: Agent asks which aspect, priorities
**Success**: Delivers prioritized improvement roadmap

### Test 5: Bug Report
**Input**: "Login doesn't work"
**Expected**: Agent asks for reproduction steps, impact, urgency
**Success**: Provides bug fix plan with root cause

## Verification Commands

```bash
# Check skill exists
ls -la ~/.agents/task-clarifier/

# Verify configuration
cat ~/.config/opencode/oh-my-opencode.json | grep task-clarifier

# View skill metadata
cat ~/.agents/task-clarifier/metadata.json

# Check documentation
wc -l ~/.agents/task-clarifier/*.md
```

## Expected Behavior

### Automatic Activation
The skill should activate when:
- Request is vague ("improve X", "add feature")
- Multiple interpretations possible
- Missing critical context
- User expresses uncertainty

### Question Flow
1. Start with high-level goal question
2. Progress to specific requirements
3. Gather constraints
4. Validate understanding
5. Generate structured output

### Output Format
Should produce:
- Clear goal statement
- Defined scope (in/out)
- Functional requirements list
- Non-functional requirements
- Constraints
- Success criteria
- Next steps

## Success Indicators

✅ Agent asks relevant questions
✅ Questions build on previous answers
✅ One question at a time
✅ Multiple choice options provided
✅ Summary before proceeding
✅ Structured requirements document generated
✅ User feels understood

## Troubleshooting

### Issue: Skill not activating
**Check**: Is task-clarifier in oh-my-opencode.json skills array?
**Fix**: Add "task-clarifier" to skills list, restart OpenCode

### Issue: Questions seem generic
**Check**: Is SKILL.md complete (348 lines)?
**Fix**: Verify SKILL.md has all sections

### Issue: No structured output
**Check**: Did clarification complete all phases?
**Fix**: Ensure Phase 3 (Validation) runs before output

## Manual Test Procedure

1. **Start OpenCode**
   ```bash
   opencode
   ```

2. **Send vague request**
   ```
   User: "Add authentication to the app"
   ```

3. **Verify agent response**
   - Should ask about auth type
   - Should provide multiple choice options
   - Should allow custom input

4. **Answer questions**
   - Provide answers one at a time
   - Agent should reference previous answers
   - Should progress through phases

5. **Check final output**
   - Should have structured requirements
   - Should include all gathered information
   - Should ask for confirmation

## Integration Test

### With Metis (Pre-Planning)
```
User: "Refactor the codebase"
→ Metis detects ambiguity
→ Loads task-clarifier
→ Gathers: scope, motivation, approach
→ Outputs: Clarified requirements
→ Feeds to Prometheus
```

### With Prometheus (Planning)
```
User: "Add new feature X"
→ Prometheus starts planning
→ Discovers missing info
→ Invokes task-clarifier
→ Gets: requirements, constraints
→ Resumes planning
```

### With Sisyphus (Building)
```
User: "Improve performance"
→ Sisyphus explores
→ Finds multiple paths
→ Invokes task-clarifier
→ Gets: priorities, targets
→ Proceeds with focus
```

## Performance Benchmarks

### Target Metrics
- **Questions per session**: <10
- **Clarity score**: >80%
- **Time to clarify**: <5 minutes
- **User satisfaction**: High

### Quality Checks
- All critical context gathered
- No ambiguity remaining
- User confirms understanding
- Clear success criteria
- Constraints identified

## Regression Tests

Run these periodically to ensure quality:

1. **Vague request handling**: "Make it better"
2. **Multiple interpretations**: "Add search"
3. **Missing context**: "Fix the bug"
4. **Complex scope**: "Redesign the UI"
5. **User uncertainty**: "I'm not sure what I need"

## Documentation Tests

Verify documentation completeness:

```bash
# Check all files exist
test -f ~/.agents/task-clarifier/metadata.json && echo "✅ metadata.json"
test -f ~/.agents/task-clarifier/SKILL.md && echo "✅ SKILL.md"
test -f ~/.agents/task-clarifier/README.md && echo "✅ README.md"
test -f ~/.agents/task-clarifier/USAGE_GUIDE.md && echo "✅ USAGE_GUIDE.md"
test -f ~/.agents/task-clarifier/INSTALLATION.md && echo "✅ INSTALLATION.md"
test -f ~/.agents/task-clarifier/SUMMARY.md && echo "✅ SUMMARY.md"

# Check line counts
wc -l ~/.agents/task-clarifier/SKILL.md | grep -q "348" && echo "✅ SKILL.md complete"
```

## Status Check

Run this to verify everything is working:

```bash
#!/bin/bash

echo "=== Task Clarifier Status Check ==="
echo ""

# Check directory
if [ -d ~/.agents/task-clarifier ]; then
    echo "✅ Skill directory exists"
else
    echo "❌ Skill directory missing"
    exit 1
fi

# Check files
for file in metadata.json SKILL.md README.md USAGE_GUIDE.md INSTALLATION.md SUMMARY.md; do
    if [ -f ~/.agents/task-clarifier/$file ]; then
        echo "✅ $file exists"
    else
        echo "❌ $file missing"
    fi
done

# Check configuration
if grep -q "task-clarifier" ~/.config/opencode/oh-my-opencode.json; then
    echo "✅ Configured in oh-my-opencode.json"
else
    echo "❌ Not in configuration"
fi

# Check documentation size
lines=$(wc -l ~/.agents/task-clarifier/*.md ~/.agents/task-clarifier/*.json 2>/dev/null | tail -1 | awk '{print $1}')
if [ "$lines" -gt 1000 ]; then
    echo "✅ Documentation complete ($lines lines)"
else
    echo "⚠️  Documentation may be incomplete ($lines lines)"
fi

echo ""
echo "=== Status: Ready to Use ==="
```

Save as `check_status.sh` and run with `bash check_status.sh`

---

**Test Status**: Ready for testing
**Expected Results**: All tests should pass
**Documentation**: Complete
**Integration**: Active
