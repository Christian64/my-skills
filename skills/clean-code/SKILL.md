---
name: clean-code 
description: Enforce consistent code style rules including naming conventions, const usage, no float numbers, self-documenting code without unnecessary comments, named regex and conditions, and small composable functions.
---

## 1. No Float Numbers

Avoid raw float numbers. Use integers scaled by a factor or named constants instead.

```ts
// ❌ Bad
const price = 19.99;
const opacity = 0.75;

// ✅ Good
const PRICE_IN_CENTS = 1999;
const OPACITY_75 = 75; // used as percentage
const DEFAULT_OPACITY = 0.75; // acceptable when it's a named constant with clear intent
```

---

## 2. Naming: Functions and Variables Must Start with an Action Verb

Functions should read like commands or questions. Use prefixes like `get`, `set`, `has`, `is`, `add`, `remove`, `build`, `fetch`, `format`, `filter`, `validate`, etc.

```ts
// ❌ Bad
function userData(id: string) { ... }
function upperCase(str: string) { ... }
const active = user.status === 'active';

// ✅ Good
function getUserData(id: string) { ... }
function formatUpperCase(str: string) { ... }
const isActive = user.status === 'active';
const hasPermission = roles.includes('admin');
const canEdit = isActive && hasPermission;
```

---

## 3. Prefer `const` Over `let`

Declare variables as `const` by default. Only use `let` when reassignment is strictly necessary.

```ts
// ❌ Bad
let users = fetchUsers();
let total = items.length;

// ✅ Good
const users = fetchUsers();
const total = items.length;

// ✅ let is acceptable only when reassignment is needed
let retries = 0;
while (retries < MAX_RETRIES) {
  retries += 1;
}
```

---

## 4. No Unnecessary Comments — Write Self-Documenting Code

If the code needs a comment to be understood, rewrite the code first. Comments are reserved for non-obvious decisions (e.g. a workaround, a business rule that can't be inferred from code).

```ts
// ❌ Bad
// Get users older than 18
const result = users.filter((u) => u.age > 18);

// ✅ Good
const isAdult = (user: User) => user.age > 18;
const adultUsers = users.filter(isAdult);

// ✅ Acceptable comment — explains a non-obvious business rule
// Minimum age is 18 per regional compliance requirement (GDPR Art. 8)
const MINIMUM_AGE = 18;
```

---

## 5. Save Complex Regex and Conditions into Named Variables

Never inline complex regex or multi-condition logic. Name them to describe their intent.

```ts
// ❌ Bad
if (/^(?=.*[A-Z])(?=.*\d)[A-Za-z\d]{8,}$/.test(password)) { ... }

if (user.age >= 18 && user.subscription === 'premium' && !user.isBanned) { ... }

// ✅ Good
const isValidPassword = /^(?=.*[A-Z])(?=.*\d)[A-Za-z\d]{8,}$/.test(password);
if (isValidPassword) { ... }

const isEligibleUser =
  user.age >= 18 &&
  user.subscription === 'premium' &&
  !user.isBanned;
if (isEligibleUser) { ... }
```

---

## 6. Keep Functions Small and Composable

A function should do one thing. If it's getting long, extract steps into named helpers. Aim for functions that read like a sentence when composed.

```ts
// ❌ Bad
function processUsers(users: User[]) {
  return users
    .filter((u) => u.gender === "male" && u.age >= 18)
    .map((u) => ({ ...u, height: u.height + 10 }));
}

// ✅ Good
const isAdultMale = (user: User) => user.gender === "male" && user.age >= 18;
const addExtraHeight = (user: User) => ({ ...user, height: user.height + 10 });

const processUsers = (users: User[]) =>
  users.filter(isAdultMale).map(addExtraHeight);
```

Compose small functions to build readable pipelines:

```ts
const getEligibleEmails = (users: User[]) =>
  users.filter(isActiveUser).filter(hasPremiumPlan).map(formatEmail);
```

---

## Summary Cheatsheet

| Rule              | ❌ Avoid                    | ✅ Prefer                              |
| ----------------- | --------------------------- | -------------------------------------- |
| Float numbers     | `0.75`, `19.99`             | Named constants                        |
| Function names    | `userData()`                | `getUserData()`                        |
| Variable names    | `active`, `valid`           | `isActive`, `isValid`                  |
| Declarations      | `let total = 5`             | `const total = 5`                      |
| Comments          | Explaining what code does   | Only for non-obvious WHY               |
| Inline conditions | `if (a && b && !c)`         | `const isEligible = a && b && !c`      |
| Inline regex      | `/^(?=.*[A-Z]).../`         | `const hasUppercase = /.../.test(val)` |
| Big functions     | One function doing 5 things | 5 small named functions composed       |