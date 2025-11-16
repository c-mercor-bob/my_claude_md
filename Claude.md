# Claude Instructions

## Core Development Guidelines

### 1. Testing Strategy
- **Minimum testing with maximum coverage**: Write the least number of tests needed to achieve comprehensive coverage
- Avoid redundant tests that verify the same behavior
- Focus on critical paths and edge cases
- Each test should validate unique functionality
- **Ensure tests are deterministic**: Tests must produce consistent results on every run (no flaky tests, no random data, no time-dependent behavior)

### 2. String Literals & Constants
- **Move reused string literals to a constants file**
  - Any string used more than once should be extracted to a constants file
  - Organize constants logically by domain/feature
- **Use enums for finite sets**
  - When a constant has a small, finite set of possible values, create an enum in an enums file
  - Prefer enums over string literals for type safety and IDE support

### 3. Code Minimalism
- **Remove extraneous "nice to have" features**
  - No human-readable printing utilities (logging will be added later when needed)
  - Avoid premature optimization or features not explicitly required
  - Keep the codebase lean and focused on core functionality
  - Don't add debugging helpers, formatters, or display utilities unless specifically requested

## General Principles
- Prioritize simplicity and maintainability
- Write code that is easy to understand and modify
- Avoid over-engineering solutions
