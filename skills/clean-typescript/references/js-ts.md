# JavaScript / TypeScript conventions

Follow ESLint and Prettier as configured in the repository, plus these rules. Prefer a clear name over a short one.

## Variables

Names are self-descriptive nouns. A comment that only restates a vague identifier means the name is wrong. `const` when the binding does not change; otherwise `let` in the smallest scope. Avoid `var`. Avoid abbreviations. Use camelCase for variables, object properties, and methods.

```typescript
// don't
const value = 2020; // current year
const bioDesc = "I hate puppies";
const first_name = "Luke";

// do
const currentYear = 2020;
const biographyDescription = "I love puppies";
const firstName = "Lucrecio";
const newUser = {
  firstName: "Albert",
  lastName: "Camus",
};
```

Convert API snake_case to camelCase before the value leaves its associated service.

## Objects

Sort object keys and named export lists alphabetically so diffs stay local and predictable.

```typescript
// don't
const user = {
  name: "John",
  email: "john@example.com",
  age: 30,
  address: "123 Main St",
};

export { userService, authService, apiClient };

// do
const user = {
  address: "123 Main St",
  age: 30,
  email: "john@example.com",
  name: "John",
};

export { apiClient, authService, userService };
```

## Domain constants

Use `SCREAMING_SNAKE_CASE` for constants shared across a component, page, or application.

```typescript
const ACCOUNT_ACTIVATION_ENDPOINT = "/account-activation";
```

## Booleans

Prefix with `is`, `has`, `can`, or `are` unless that prefix would make the name less descriptive.

```typescript
// don't
const redBackground = true;

// do
const isRedBackground = true;
```

Do not pass a boolean without a label.

```typescript
// don't
function getColor(isRed: boolean) {
  return isRed ? "#913122" : "#2b6b46";
}
getColor(true);

// do
function getColor(color: "red" | "green") {
  return color === "red" ? "#913122" : "#2b6b46";
}
getColor("red");

// or
function getColor({ isRed }: { isRed: boolean }) {
  return isRed ? "#913122" : "#2b6b46";
}
getColor({ isRed: true });
```

## Functions

Like variables, function names should be self-descriptive. Unlike variables, they should be verbs: they describe the action the function will undertake.

### Use self-descriptive verb names

```typescript
interface IGetHungoverArgs {
  drunk: number;
  person: IHuman;
}

// don't
function hungover(person: IHuman, drunk: number) {}

// do
function getHungover(args: IGetHungoverArgs) {}
```

### Use function declarations instead of function expressions

Use function declarations, not function expressions, except for lambdas used as callbacks.

```typescript
// don't
const removeTrailingCommas = (name: string) => name.replace(/,\s*$/, "");

// do
function removeTrailingCommas(name: string) {
  return name.replace(/,\s*$/, "");
}

const studentAges = students.map(({ age }: IStudent) => age);
```

Named declarations also hoist, so the function can be used before its declaration.

### Avoid exporting anonymous functions as components

Named exports keep stack traces readable.

```typescript
// don't
export default function (name: string) {
  return `Hello ${name}!`;
}
export default (name: string) => `Hello ${name}!`;

// do
export default function getGreeting(name: string) {
  return `Hello ${name}!`;
}
```

### Take a single typed `args` or `props` object

Functions receive one object parameter, not a list of positional arguments. Name it `args` for ordinary functions and `props` for React components. Type it as `I<FunctionName>Args` or `I<ComponentName>Props`. Destructure on a single line so every field is labelled at the call site and can be skipped or reordered.

Lambdas used as callbacks may keep a primitive argument when the host API requires it (`map`, `filter`, event handlers).

```typescript
interface IGreetArgs {
  age: number;
  name: string;
  nationality: string;
  surname: string;
}

// don't
function greet(name, surname, age, nationality) {
  return `Hello ${name} ${surname}, you're ${age} years old and from ${nationality}`;
}
greet("Lisa", "Simpson", 12, "Springfield");

// do
function greet(args: IGreetArgs) {
  const { age, name, nationality, surname } = args;
  return `Hello ${name} ${surname}, you're ${age} years old and from ${nationality}`;
}
greet({ age: 12, name: "Lisa", nationality: "Springfield", surname: "Simpson" });
```

```typescript
interface IHomePageProps {
  title: string;
}

function HomePage(props: IHomePageProps) {
  const { title } = props;
  return <h1>{title}</h1>;
}
```

### Prefer early returns and guard clauses over else

Avoid `else`. Use early returns and guard clauses to reduce nesting and cyclomatic complexity. Keep the happy path at the bottom.

```typescript
// don't
function processUser(user: IUser | null) {
  if (user) {
    if (user.isActive) {
      if (user.hasPermission) {
        return performAction(user);
      } else {
        return { error: "No permission" };
      }
    } else {
      return { error: "User inactive" };
    }
  } else {
    return { error: "User not found" };
  }
}

// do
function processUser(user: IUser | null) {
  if (!user) {
    return { error: "User not found" };
  }

  if (!user.isActive) {
    return { error: "User inactive" };
  }

  if (!user.hasPermission) {
    return { error: "No permission" };
  }

  return performAction(user);
}
```

## Classes, constructors, and React components

Any function used as a prototype or template to create objects starts with a capital letter: React components, classes, and constructor functions.

```typescript
// don't
export default function homePage() {
  return <div />;
}

// do
export default function HomePage() {
  return <div />;
}

class Rectangle {
  constructor(height, width) {
    this.height = height;
    this.width = width;
  }
}
```

Declare React components as functions, not classes.

## Private fields and functions

Anything not part of the module's exported interface is private. Prefix it with `_` so readers know a change stays inside the current module.

```typescript
function _getIsHidden() {
  return state.errorMessage === "";
}
```

## Services

A service is not a class. It is a `*.service.ts` file that default-exports an object of non-instantiable, usually pure functions grouped around one task. Prefer no side effects. That split keeps UI free of stateless logic and makes a test double on the default export straightforward.

If the host framework requires an instantiable provider (for example a NestJS `@Injectable()`), follow that framework's service skill or convention instead of forcing an object export.

```typescript
function getHasLowercaseChar(password: string) {
  return /[a-z]/.test(password);
}

function getHasMinimumLength(password: string) {
  return password.length >= MIN_REQUIRED_LENGTH;
}

function getHasNumber(password: string) {
  return /\d/.test(password);
}

function getIsValidPassword(password: string) {
  const hasLowercaseChar = getHasLowercaseChar(password);
  const hasMinimumLength = getHasMinimumLength(password);
  const hasNumber = getHasNumber(password);
  return hasLowercaseChar && hasMinimumLength && hasNumber;
}

export default {
  getHasLowercaseChar,
  getHasMinimumLength,
  getHasNumber,
  getIsValidPassword,
};
```

Name the file from the task, for example `password-validation.service.ts`. Export every public function on that default object.

## Types and interfaces

Use a descriptive noun prefixed with `I`. The prefix marks the name as a type and avoids clashes with values or classes.

```typescript
// don't
interface Money {
  amount: number;
  currency: Currency;
}

// do
interface IMoney {
  amount: number;
  currency: ICurrency;
}
```

- Use nouns
- Function arguments: `I<FunctionName>Args`
- Component props: `I<ComponentName>Props`
- Function return values: `I<FunctionName>ReturnValue`

## Files

Use dash-case filenames. Do not use camelCase or snake_case file names; case-insensitive filesystems make those renames unsafe.

Add a suffix for the file's role:

```text
<name>.<type>.ts
<name>.<type>.tsx
```

Examples:

- `user-profile.view.tsx`
- `user-profile.controller.ts`
- `user-profile.service.ts`
- `user-profile.repository.ts`
- `user-profile.spec.tsx`
