# Vitest Guidelines

## 1. Prefer synchronous `expect()` over asynchronous `await expect.element()`

Most of the time, `await expect.element` is not needed. Only use it for truly asynchronous operations.

```tsx
// ❌ Bad — The email input should be already rendered, so we don't need to await it.
await render(<Form />);
await expect.element(getByRole("textbox", { name: /email/i })).toBeVisible();

// ✅ Good — We can use synchronous expect() since the email input is already rendered.
await render(<Form />);
expect(getByRole("textbox", { name: /email/i })).toBeVisible();

// ✅ Good — We must wait for the asynchronous operation to complete before asserting the error message.
await render(
  <Form
    onSubmit={async () => {
      await new Promise((resolve) => setTimeout(resolve, 1000));
      return { error: "Invalid email address" };
    }}
  />,
);

await getByRole("button", { name: /submit/i }).click();

const email = getByRole("textbox", { name: /email/i });
await expect.element(email).toHaveAccessibleDescription("Invalid email address");
```

## 2. Don't use `expect(locator.element())`

`expect(locator.element())` is redundant. Vitest already resolves the locator to an element automatically. Just use `expect(locator)` instead.

```tsx
// ❌ Bad
expect(getByRole("textbox", { name: /email/i }).element()).toBeVisible();

// ✅ Good
expect(getByRole("textbox", { name: /email/i })).toBeVisible();
```

## 3. Don't use `{ exact: true }` in queries

`{ exact: true }` is the default behavior for locator queries, so specifying it is redundant.

```tsx
// ❌ Bad
const email = getByRole("textbox", { name: /email/i, exact: true });

// ✅ Good
const email = getByRole("textbox", { name: /email/i });
```
