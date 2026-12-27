---
name: react-code-style-guide
description: Write clean and maintainable React code. Use it whenever you have to write or review React code.
---

# React Code Style Guide

Read the following guidelines before writing React code, or when you're asked to review it. It will help you write clean and maintainable code that is easy to read and understand.

## 1. Merge Tailwind classes with `cn`

When you need to merge variables that contain Tailwind classes, like a `className` prop, **NEVER use string concatenation or template literals**. Instead, use the `cn` library.

```jsx
// ❌ Bad
<div className={`bg-red-500 ${className ?? ""}`} />

// ✅ Good
<div className={cn('bg-red-500', className)} />

// ❌ Bad
<div className={`bg-red-500 ${isActive ? 'text-white' : 'text-black'}`} />

// ✅ Good
<div className={cn('bg-red-500', isActive ? 'text-white' : 'text-black')} />
```

If the `cn` library isn't installed, install it with the following command:

```bash
pnpm add cn
```

### Why?

`cn` uses tailwind-merge internally, a library that makes sure Tailwind classes are correctly merged and de-duplicated, in order to avoid specificity issues. This avoids common bugs and mistakes when merging classes with string concatenation.

## 2. Keep layout-related styles in parent components

When you have a component that is used in multiple places, **avoid passing layout-related styles as props**. Instead, keep those styles in the parent component.

```jsx
// ❌ Bad
function Button({ className }) {
  //! This button shouldn't known it's inside a flex container, so it shouldn't have `flex-1` here.
  return <button className="px-4 py-2 rounded flex-1" />;
}

function Parent() {
  return (
    <div className="flex gap-4">
      <Button />
      <Button />
    </div>
  );
}

// ✅ Good
function Button({ className }) {
  return <button className={cn("px-4 py-2 rounded", className)} />;
}

function Parent() {
  return (
    <div className="flex gap-4">
      <Button className="flex-1" />
      <Button className="flex-1" />
    </div>
  );
}
```

### Why?

Child components shouldn't know whether they're inside a flex container, a grid, or any other layout. By keeping layout-related styles in the parent component, you can easily change the layout without having to modify the child components.
