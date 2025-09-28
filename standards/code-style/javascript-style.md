# Javascript Style Guide

## Core Principles
- Don't overuse emojis
- Don't overuse try catch to catch every errors. It's good to catch them, but don't overuse it
- Don't print everything (avoid excessive console.log)
- Add comments when necessary
- Add comments to almost all function even as a single line to explain what the function does
- Don't overcomplicate functions

## Code Organization
- Use const for variables that won't be reassigned, let for those that will
- Prefer arrow functions for callbacks and short functions
- Use descriptive variable and function names
- Keep functions focused on a single responsibility
- Limit function length to ~20-30 lines when possible
- Use camelCase for variables and functions, PascalCase for classes

## Modern JavaScript Features
- Use template literals instead of string concatenation
- Prefer destructuring assignment when appropriate
- Use async/await over Promise chains when possible
- Use optional chaining (?.) and nullish coalescing (??) operators
- Prefer spread operator over Object.assign or array methods when suitable

## Error Handling
- Use specific error types instead of generic Error
- Handle errors at appropriate levels, not everywhere
- Use early returns to avoid deeply nested conditionals
- Validate input parameters at function entry points

## Functions and Methods
- Use pure functions when possible (no side effects)
- Return meaningful values or throw descriptive errors
- Use default parameters instead of checking for undefined
- Prefer functional programming patterns (map, filter, reduce) over loops

## Asynchronous Programming
- Always handle Promise rejections
- Use Promise.all() for concurrent operations
- Avoid callback hell with proper async/await usage
- Handle loading states and errors in async operations

## DOM and Event Handling
- Use event delegation for dynamic content
- Remove event listeners when components unmount
- Use semantic HTML elements when possible
- Avoid inline event handlers in HTML

## Performance and Best Practices
- Use debouncing/throttling for frequently triggered events
- Minimize DOM manipulations by batching changes
- Use requestAnimationFrame for animations
- Cache expensive computations when appropriate
- Prefer native methods over third-party libraries for simple operations

## Code Quality
- Use ESLint and Prettier for consistent formatting
- Write unit tests for critical functions
- Use meaningful test descriptions
- Keep test files organized and well-documented
- Use TypeScript when working on larger projects

## Package Management
- Use npm or yarn for dependency management
- Keep package.json dependencies up to date
- Use exact versions for critical dependencies
- Document any special installation or setup requirements