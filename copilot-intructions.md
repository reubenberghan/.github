# GitHub Copilot Instructions

## Code Quality Guidelines

### Comments

Only use comments where the code's purpose or behavior is not immediately clear from reading the code itself.

**Avoid comments that:**
- Restate what the code does (e.g., `// Set user name` before `setUserName(name)`)
- Describe the obvious (e.g., `// Loop through items` before a `for` loop)
- Are redundant with clear variable/function names

**Use comments when:**
- Explaining complex business logic or algorithms
- Documenting workarounds or non-obvious solutions
- Clarifying external API or library behavior quirks
- Providing context for unusual or counterintuitive code
- Explaining why something is done a certain way (not what is being done)

**Examples:**

```typescript
// Good - explains WHY, which isn't obvious
intentId: data.intentId || undefined, // server will look for intent that id is empty string and throw 404

// Bad - restates WHAT the code does
dispatch(resetFormDirty()) // Reset the form dirty state

// Good - self-documenting code, no comment needed
dispatch(resetFormDirty())
```

### Code Organization

- Prefer self-documenting code with clear naming over comments
- Use descriptive variable and function names
- Extract complex logic into well-named functions
- Group related code logically
