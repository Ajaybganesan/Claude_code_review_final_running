# 🔍 Code Review Report

## Summary

| Metric | Value |
|--------|-------|
| **Overall Score** | 25/100 |
| **Files Reviewed** | 1 |
| **Critical Issues** | 6 |
| **High Priority Tests** | 3 |
| **Refactoring Opportunities** | 7 |

## 🎯 Top Recommendations

1. 🚨 **Security**: URGENT: Three newly added functions contain SQL injection vulnerabilities. searchTodos (line 115), searchTodosByStatus (line 125), and getTodosByUser (line 136) all use string interpolation/concatenation instead of parameterized queries. These must be rewritten to use parameterized queries ($1, $2 syntax) before this PR can be merged. Attackers can inject arbitrary SQL commands through these functions.
   - Files: src/todo.ts

2. 🚨 **Testing**: Zero test coverage for three new security-critical functions. The three vulnerable search functions (searchTodos, searchTodosByStatus, getTodosByUser) have NO tests. Must add comprehensive tests including security tests to demonstrate SQL injection vulnerabilities can be caught. Additionally, 7 core async database functions (createTodo, getAllTodos, getTodoById, updateTodoStatus, deleteTodo) lack test coverage.
   - Files: src/todo.ts, src/todo.test.ts

3. ⚠️ **Type Safety**: Parameter type mismatch in searchTodosByStatus. Function parameter 'completed' is typed as string but should be boolean to match database schema and prevent type confusion. This can cause unexpected comparisons with database boolean values.
   - Files: src/todo.ts

4. ⚠️ **Input Validation**: New search functions lack input validation. searchTodos accepts keyword without length checks (can cause performance issues), searchTodosByStatus accepts any string, and getTodosByUser accepts any user ID without format validation. Add validation to all three functions to prevent malformed or malicious inputs.
   - Files: src/todo.ts

5. 📝 **Code Quality**: Significant code duplication in database query patterns. All database functions follow similar patterns for executing queries and type casting. Extract generic executeQuery and executeSelectQuery helper functions to centralize error handling, reduce duplication, and improve maintainability across the module.
   - Files: src/todo.ts

## 📁 File Details

### 📄 `src/todo.ts`

**Quality Score:** 25/100 | **Coverage:** ~25%

#### Issues (12)
  - Line 115: `critical` SQL Injection vulnerability in searchTodos function. User input 'keyword' is directly interpolated into SQL query using template literal without parameterization or escaping. An attacker can inject arbitrary SQL commands.
  - Line 116: `critical` SQL Injection vulnerability via LIKE clause without input validation. The keyword is wrapped in wildcards and directly injected, making it vulnerable to SQL injection attacks.
  - Line 125: `critical` SQL Injection vulnerability in searchTodosByStatus function. The 'completed' parameter is concatenated directly into SQL query via string concatenation without parameterization or validation.

  *...and 9 more*

#### Test Gaps (10)
  - `Line 115-120: searchTodos(keyword: string)` (critical priority)
  - `Line 125-131: searchTodosByStatus(completed: string)` (critical priority)

  *...and 8 more*

#### Refactoring Opportunities (7)
  - **pattern-improvement**: Critical SQL Injection vulnerability in searchTodos. The function directly interpolates user input into SQL query using template literals without parameterization. This allows attackers to execute arbitrary SQL commands.
  - **pattern-improvement**: Critical SQL Injection vulnerability using string concatenation. The completed parameter is directly concatenated without validation or parameterization, allowing SQL injection.

  *...and 5 more*

---

*Generated at 2026-12-07T00:00:00Z • Duration: 0ms*
