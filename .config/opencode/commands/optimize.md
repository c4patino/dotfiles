---
description: Analyze code for performance, security, and potential issues
agent: plan
---

# Optimize

Analyze the specified files or directories for improvements.

**Input**: Optionally specify files or directories after `/optimize`. If omitted, analyze the current context.

## Analysis Process

1. **Performance**: Identify algorithmic inefficiencies (nested loops, redundant computation, unnecessary allocations). Check for blocking I/O where async would fit. Spot missing caching opportunities and framework-specific anti-patterns (excessive re-renders, N+1 queries, chunky bundles).

2. **Security**: Check for missing or weak input validation (injection vectors, path traversal, XSS). Verify authentication and authorization checks are in place. Spot sensitive data in logs, errors, or client bundles. Flag outdated or vulnerable dependencies, running the project's dependency audit tool if one is available (e.g., `npm audit`, `cargo audit`, `pip-audit`).

3. **Reliability**: Find missing error handling (uncaught exceptions, silent failures, poor error messages). Identify edge-case gaps (null/undefined, empty collections, race conditions, network failures). Spot hard-coded limits and single points of failure.

4. **Maintainability**: Detect code duplication and overly complex functions. Find tight coupling between modules. Note missing documentation on critical logic.

## Report

Structure findings by priority and include file:line references with concrete recommendations:

- **Critical**: Security vulnerabilities and performance bottlenecks that need immediate attention
- **Important**: Significant improvements and edge cases to handle
- **Nice to have**: Code quality improvements and minor optimizations

## Behavior

- Report only. Do not modify files. Apply fixes only if the user asks afterward.
