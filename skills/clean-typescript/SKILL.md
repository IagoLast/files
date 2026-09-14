---
name: clean-typescript
description: Write, refactor, or review TypeScript and JavaScript using repository clean-code conventions for naming, functions, objects, booleans, services, types, files, and private members. Use when adding or changing .ts/.tsx/.js/.jsx files, reviewing diffs, renaming identifiers, extracting functions or services, or when the user mentions clean TypeScript, clean code, JS/TS style, naming, or eslint conventions.
---

# Clean TypeScript

Write the smallest TypeScript or JavaScript that a teammate can read without hunting for meaning. Follow this repository's JS/TS conventions, not generic style opinions.

## Compatibility

These rules apply to TypeScript and JavaScript. Inspect nearby files before changing style. If a file already follows a local exception that the task is not meant to change, keep that exception and note it.

This skill covers language, naming, and file naming. Do not use it to impose frontend architecture, routing, or browser-testing structure.

## Default mode: write, refactor, or review

1. Read [references/js-ts.md](references/js-ts.md) completely before adding or rewriting identifiers, functions, types, files, or services.
2. Inspect nearby files for existing names, suffixes, and export shape. Follow the project's ESLint and Prettier; do not invent formatting.
3. Name values as nouns, functions as verbs, types as `I…` nouns, and classes or React components in PascalCase.
4. Prefer `const`, function declarations, early returns, and a single typed `args` or `props` object as the function parameter.
5. Keep services as default-exported objects of pure functions in `*.service.ts`. Do not model a service as an instantiable class unless the host framework requires it (for example NestJS).
6. Convert API snake_case to camelCase before that data leaves its associated service.
7. Name files in dash-case with a type suffix (`*.service.ts`, `*.view.tsx`, `*.controller.ts`).
8. Run the relevant test, typecheck, lint, and build after each code change.

For a read-only review, do not modify code. Report concrete convention violations, why they hurt readability or diffs, and the smallest rename or reshape that would fix them.

## Non-negotiable rules

- Use self-descriptive names. Do not abbreviate. Do not use comments to explain a vague identifier.
- Use camelCase for variables, properties, and methods. Use `SCREAMING_SNAKE_CASE` only for domain constants.
- Name classes, constructor functions, and React components in PascalCase.
- Prefix booleans with `is`, `has`, `can`, or `are` unless that prefix would hide the meaning.
- Do not pass a bare boolean positional argument. Put flags on the `args` or `props` object.
- Declare functions with `function name()` unless the value is a callback or other lambda.
- Export named functions. Do not export anonymous functions or default arrow components.
- Give each function a single object parameter named `args`, or `props` for React components. Type it as `I<FunctionName>Args` or `I<ComponentName>Props`. Destructure it on one line.
- Prefer guard clauses and early returns. Do not nest `else` when a return already handled the case.
- Prefix unexported fields and functions with `_`.
- Name interfaces `I` plus a noun. Name function argument types `I<FunctionName>Args`, component props `I<ComponentName>Props`, and return types `I<FunctionName>ReturnValue`.
- Keep object keys and export lists in alphabetical order.
- Use dash-case filenames with a content-type suffix. Do not use camelCase or snake_case filenames.
- Keep services as collections of pure functions with a default export of every exported function.

## Review checklist

- [ ] Names describe the value or action without a comment
- [ ] Booleans and constants use the required prefixes and casing
- [ ] Classes and React components are PascalCase; other functions are camelCase verbs
- [ ] Functions are declarations, verbs, and early-return shaped
- [ ] Functions take one typed `args` or `props` object, not a list of positional parameters
- [ ] Private members are `_` prefixed and unexported
- [ ] Services are pure, default-exported objects in `*.service.ts`
- [ ] Types use `I…`, including Args and ReturnValue aliases
- [ ] Object keys and named exports are alphabetical
- [ ] Files are dash-case with a type suffix
- [ ] snake_case from APIs does not leave the associated service
- [ ] Formatting matches the project's ESLint and Prettier
