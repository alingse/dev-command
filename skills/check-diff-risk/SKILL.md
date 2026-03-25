---
description: Pre-commit risk assessment for code changes
---

# Check Diff Risk

Perform a comprehensive risk assessment before committing code changes.

## Execution Steps

1. **Analyze Changes**
   - Run `git status` to see staged and unstaged files
   - Run `git diff` to review unstaged changes
   - Run `git diff --cached` to review staged changes

2. **Assess Risk Levels**

   **High Risk** (Critical issues requiring immediate attention):
   - Security vulnerabilities (SQL injection, XSS, authentication flaws)
   - Data loss or corruption risks
   - Infinite loops or recursive calls
   - Missing error handling on critical paths
   - Breaking API changes
   - Database schema migrations without rollback

   **Medium Risk** (Issues that should be reviewed):
   - Performance bottlenecks
   - Missing input validation
   - Insufficient test coverage
   - Race conditions or concurrency issues
   - Configuration changes
   - Dependency updates with breaking changes

   **Low Risk** (Minor improvements):
   - Code style inconsistencies
   - Variable naming improvements
   - Comment additions
   - Non-logic refactoring

3. **Provide Recommendations**
   - For each identified risk, suggest specific fixes
   - Prioritize issues by severity
   - Flag anything that needs additional review

4. **Report Output**
   - Display findings directly to user
   - Do not create new files unless requested

## Usage

```
/check-diff-risk
```

## Example Output

```
## Risk Assessment

### High Risk
- [SQL Injection] User input directly concatenated into query at line 42
  - **Fix**: Use parameterized queries
- [Missing Error Handler] API response not checked for errors

### Medium Risk
- [Performance] N+1 query pattern in getUserOrders()
  - **Fix**: Use eager loading or batch queries
- [Validation] Missing input sanitization on form data

### Low Risk
- [Style] Inconsistent naming: `user_name` vs `userName`
```
