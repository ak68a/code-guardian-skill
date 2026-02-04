# Review Checklist

Detailed post-implementation review. Run through each section.

## 1. Conceptual Correctness

- [ ] **Invariants**: Are loop bounds, null checks, and edge cases correct?
- [ ] **Data flow**: Does data move through the system as intended?
- [ ] **Off-by-one**: Check array indices, ranges, pagination, counts
- [ ] **State management**: Are mutations happening where expected?
- [ ] **Error paths**: What happens when things fail?

## 2. Scope Integrity

- [ ] **Files touched**: List all modified files. Were any unexpected?
- [ ] **Functions changed**: List all. Any outside stated scope?
- [ ] **Comments altered**: Any comment changes unrelated to task?
- [ ] **Formatting changes**: Any reformatting of unrelated code?
- [ ] **Deleted code**: Anything removed that wasn't discussed?

Report: "Scope check: Modified [X]. Unrelated changes: [none/list]"

## 3. Dead Code Scan

Search for:
- [ ] Unused imports
- [ ] Unused variables  
- [ ] Unused functions/methods
- [ ] Commented-out code blocks
- [ ] Orphaned helper functions from earlier iterations
- [ ] TODO comments that are now done

## 4. Complexity Audit

For each abstraction, ask:
- [ ] Is this class necessary, or would functions suffice?
- [ ] Is this interface used by more than one implementation?
- [ ] Is this "flexible" code actually exercising that flexibility?
- [ ] Could nested structures be flattened?

**Red flags**:
- Factory patterns with one product
- Interfaces with one implementation  
- Config objects with one configuration
- Generic type parameters used for only one type

## 5. API Consistency Check

- [ ] Do function signatures match existing codebase style?
- [ ] Are naming conventions consistent? (camelCase vs snake_case, etc.)
- [ ] Do similar operations have similar interfaces?
- [ ] Are parameters in consistent order across related functions?
- [ ] Any accumulated flags/options that signal a needed refactor?

## 6. Simplification Opportunities

After completing implementation, explicitly check:
- [ ] Can any function be inlined?
- [ ] Can any class become a function?
- [ ] Can any multi-file structure become single-file?
- [ ] Are there repeated patterns that suggest a simpler abstraction?
- [ ] Would a different approach cut lines by 50%+?

If yes to any: offer simplified version unprompted.

## 7. Test Coverage (if applicable)

- [ ] Are edge cases tested?
- [ ] Are error paths tested?
- [ ] Do tests actually assert meaningful things?
- [ ] Any tests testing implementation details rather than behavior?

## Summary Template

After review, report:

```
## Guardian Post-Flight

**Scope**: Modified [files]. No unrelated changes. / Unrelated changes: [list]
**Dead code**: None found. / Found: [list]  
**Complexity**: Appropriate. / Could simplify: [suggestions]
**Line count**: [N] lines. Minimal version possible: [yes/no]
**Assumptions made**: [list any that weren't explicitly confirmed]
```
