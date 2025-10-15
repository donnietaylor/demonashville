# Known Issues and Workarounds

This document tracks known issues with AI agents and their workarounds. Before reporting a new issue, please check this list to see if your problem already has a solution.

> **Note**: This is a living document. If you discover a new workaround, please contribute by creating a pull request or commenting on the related issue.

## Table of Contents

- [Coding Agent Issues](#coding-agent-issues)
- [Testing Agent Issues](#testing-agent-issues)
- [Documentation Agent Issues](#documentation-agent-issues)
- [Code Review Agent Issues](#code-review-agent-issues)
- [General AI Agent Issues](#general-ai-agent-issues)

---

## Coding Agent Issues

### Issue: Code Completion Suggests Deprecated APIs

**Affected Agents**: GitHub Copilot, various AI coding assistants

**Description**: AI agents sometimes suggest deprecated APIs or outdated library methods.

**Workaround**:
1. Explicitly mention "using the latest API" in your prompt
2. Include the library version in your prompt
3. Add a comment specifying the target version before requesting suggestions
4. Review generated code against current documentation

**Example Prompt**:
```
// Using React 18.2 latest hooks API
// Create a custom hook for fetching data
```

**Related Issues**: TBD

---

### Issue: AI Generates Code with Hardcoded Values

**Affected Agents**: Multiple

**Description**: AI sometimes generates code with hardcoded values instead of using configuration or environment variables.

**Workaround**:
1. Explicitly request "configurable" or "parameterized" code
2. Ask for environment variable usage
3. Mention configuration files in your prompt
4. Request dependency injection patterns

**Example Prompt**:
```
Create a database connection function that uses environment variables for configuration
```

**Related Issues**: TBD

---

### Issue: Incomplete Error Handling

**Affected Agents**: Multiple

**Description**: AI-generated code may lack comprehensive error handling.

**Workaround**:
1. Explicitly request error handling in your prompt
2. Ask for try-catch blocks or error boundaries
3. Request specific error types to handle
4. Ask for logging in error cases

**Example Prompt**:
```
Create an API call function with comprehensive error handling, logging, and retry logic
```

**Related Issues**: TBD

---

## Testing Agent Issues

### Issue: Generated Tests Lack Edge Cases

**Affected Agents**: Multiple

**Description**: AI-generated tests often focus on happy path scenarios and miss edge cases.

**Workaround**:
1. Explicitly request edge case coverage
2. List specific scenarios to test
3. Ask for boundary value tests
4. Request negative test cases

**Example Prompt**:
```
Generate Jest tests for this function including edge cases:
- null/undefined inputs
- empty arrays
- boundary values
- error conditions
```

**Related Issues**: TBD

---

### Issue: Flaky Tests Generated

**Affected Agents**: Multiple

**Description**: AI sometimes generates tests that depend on timing, random values, or external state.

**Workaround**:
1. Request deterministic tests explicitly
2. Ask for proper mocking of time-dependent code
3. Specify need for test isolation
4. Request seed values for random tests

**Example Prompt**:
```
Create deterministic unit tests with all external dependencies mocked
```

**Related Issues**: TBD

---

## Documentation Agent Issues

### Issue: Generic Documentation Without Context

**Affected Agents**: Multiple

**Description**: AI generates documentation that's too generic and lacks project-specific context.

**Workaround**:
1. Provide context about your project
2. Share existing documentation style
3. Request specific examples
4. Ask for use-case scenarios

**Example Prompt**:
```
Generate API documentation for this authentication service, including usage examples, error codes, and rate limiting information
```

**Related Issues**: TBD

---

### Issue: Inconsistent Documentation Format

**Affected Agents**: Multiple

**Description**: AI may not follow your project's documentation conventions.

**Workaround**:
1. Specify documentation format (JSDoc, JavaDoc, etc.)
2. Provide format examples
3. Request consistency with existing docs
4. Use documentation linters

**Example Prompt**:
```
Add JSDoc comments following our project standard (see example below)
[paste example]
```

**Related Issues**: TBD

---

## Code Review Agent Issues

### Issue: False Positive Security Warnings

**Affected Agents**: Multiple

**Description**: AI review agents may flag secure code as vulnerable.

**Workaround**:
1. Provide context about security measures in place
2. Explain why certain patterns are used
3. Request specific security concern analysis
4. Use specialized security tools for validation

**Related Issues**: TBD

---

### Issue: Suggestions Don't Consider Performance Trade-offs

**Affected Agents**: Multiple

**Description**: AI may suggest "cleaner" code that performs worse.

**Workaround**:
1. Request performance analysis
2. Ask about time/space complexity
3. Specify performance requirements
4. Request benchmarking suggestions

**Related Issues**: TBD

---

## General AI Agent Issues

### Issue: Context Window Limitations

**Affected Agents**: All

**Description**: AI agents have limited context windows and may forget earlier conversation or code.

**Workaround**:
1. Keep conversations focused on one topic
2. Re-provide important context when needed
3. Break large tasks into smaller chunks
4. Summarize key points periodically

**Related Issues**: TBD

---

### Issue: Rate Limiting / Throttling

**Affected Agents**: Multiple

**Description**: AI services may throttle requests during high usage.

**Workaround**:
1. Pace your requests
2. Batch similar requests
3. Use local caching when possible
4. Schedule intensive tasks during off-peak hours

**Related Issues**: TBD

---

### Issue: Language/Framework Version Mismatches

**Affected Agents**: Multiple

**Description**: AI may generate code for different language or framework versions than you're using.

**Workaround**:
1. Always specify versions in prompts
2. Include version info in file comments
3. Update project configuration files
4. Validate against your target version

**Example**:
```
# Python 3.11, Django 4.2
Create a view that handles file uploads
```

**Related Issues**: TBD

---

## Contributing to This Document

Found a new issue or workaround? Please:

1. Check if the issue is already listed
2. Create a new issue using the appropriate template
3. Once confirmed, add it to this document via pull request
4. Follow the existing format for consistency

### Format Template

```markdown
### Issue: [Short Title]

**Affected Agents**: [List of agents]

**Description**: [Clear description of the issue]

**Workaround**:
1. [Step-by-step workaround]
2. [Additional steps if needed]

**Example Prompt** (if applicable):
```
[Example code or prompt]
```

**Related Issues**: #[issue-number]
```

---

## Additional Resources

- [Best Practices](best-practices.md) - Tips for working with AI agents
- [Contributing Guide](../CONTRIBUTING.md) - How to contribute to this repository
- [Issue Templates](../.github/ISSUE_TEMPLATE/) - Report new issues

---

*Last Updated: 2025-10-15*
*This document is community-maintained. Contributions are welcome!*
