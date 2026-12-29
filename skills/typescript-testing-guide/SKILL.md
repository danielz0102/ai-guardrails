---
name: typescript-testing-guide
description: Write clean and maintainable tests. Use it when you have to write or review tests in TypeScript, with any testing framework.
---

# TypeScript Testing Guide

These guidelines help you write clean and maintainable tests in TypeScript that are self-contained and easy to read. Use it when you have to write or review tests in TypeScript, with any testing framework.

For specific Vitest guidelines, see [Vitest Guidelines](references/vitest-guidelines.md)

## 1. Embrace accidental duplication

Accidental duplication is when you have two pieces of code that look similar but are actually doing different things. Don't make a premature abstraction.

```ts
// ❌ Bad — If a test needs a different data, we can't modify only that test without affecting the others.

function createTestUser() {
  return createUser({
    role: "admin",
    status: "active",
  });
}

it("allows an administrator to delete a project", () => {
  expect(canDeleteProject(createTestUser())).toBe(true);
});

it("allows an active user to create a project", () => {
  expect(canCreateProject(createTestUser())).toBe(true);
});

// ✅ Good — If a test needs different data, we can modify only that test without affecting the others.

it("allows an administrator to delete a project", () => {
  const user = createUser({
    role: "admin",
    status: "active",
  });

  expect(canDeleteProject(user)).toBe(true);
});

it("allows an active user to create a project", () => {
  const user = createUser({
    role: "admin",
    status: "active",
  });

  expect(canCreateProject(user)).toBe(true);
});
```

## 2. Avoid essential duplication

Essential duplication is when you have two pieces of code that represent the same knowledge, concept, or responsibility. This is a good candidate for abstraction.

```ts
// ❌ Bad — How to create an authenticated user is duplicated in every test.

it("returns the user's projects", async () => {
  const user = await db.users.create({ name: "Daniel" });
  const token = await generateToken(user.id);

  const response = await api.get("/projects", {
    headers: { Authorization: `Bearer ${token}` },
  });

  expect(response.status).toBe(200);
});

it("returns the user's settings", async () => {
  const user = await db.users.create({ name: "Daniel" });
  const token = await generateToken(user.id);

  const response = await api.get("/settings", {
    headers: { Authorization: `Bearer ${token}` },
  });

  expect(response.status).toBe(200);
});

// ✅ Good — Authenticated user logic only needs to be changed in one place.

async function createAuthenticatedClient() {
  const user = await db.users.create({ name: "Daniel" });
  const token = await generateToken(user.id);

  return createApiClient({
    headers: { Authorization: `Bearer ${token}` },
  });
}

it("returns the user's projects", async () => {
  const client = await createAuthenticatedClient();

  const response = await client.get("/projects");

  expect(response.status).toBe(200);
});

it("returns the user's settings", async () => {
  const client = await createAuthenticatedClient();

  const response = await client.get("/settings");

  expect(response.status).toBe(200);
});
```

## 3. Use RegEx for Flexible Assertions

Regular expressions allow more flexibility in the expected output.

```ts
// ❌ Bad — Fails if the output changes slightly.
expect(password).toHaveAccessibleDescription(
  "Password must be at least 8 characters long and contain at least one uppercase letter, one lowercase letter, and one number.",
);

// ✅ Good — Allows for variations in the output while still ensuring the test passes.
expect(password).toHaveAccessibleDescription(
  /^(?=.*\b8 characters\b)(?=.*\buppercase\b)(?=.*\blowercase\b)(?=.*\bnumber\b)/is,
);
```
