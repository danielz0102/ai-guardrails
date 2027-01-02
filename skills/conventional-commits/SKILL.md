---
name: conventional-commits
description: Write clear and consistent commit messages using the Conventional Commits specification. Use it when you have to write commit messages, or when you're asked about commit conventions.
---

# Conventional Commits

Stick to the Conventional Commits specification when writing commit messages. The format is as follows:

```
<type>(<scope>): <subject>

<body>
```

Where:

- **type**: Type of change. Common types include:
  - `feat`: A new feature or enhancement
  - `fix`: A bug fix
  - `docs`: Documentation changes
  - `style`: Code style changes (formatting, missing semicolons, etc.)
  - `refactor`: Code refactoring without changing functionality
  - `test`: Adding or updating tests
  - `chore`: Maintenance tasks (e.g., updating dependencies, build scripts)
  - `build`: Changes that affect the build system or external dependencies
  - `perf`: Performance improvements
  - `ci`: Changes to CI/CD configuration files and scripts
  - `ai`: Changes related to AI configuration (e.g., AGENTS.md, agent skills)
- **scope** (optional): **Only for monorepos**. This is the specific package affected. If multiple packages are affected, or changes are in the root package, omit this field.
- **subject**: A brief description of _what_ changed. Use the imperative mood (e.g., "add feature" instead of "added feature"). Don't capitalize the first letter and don't end with a period.
- **body** (optional): A more detailed prose describing _why_ the change was made. It may include one or more paragraphs. There's no length limit. **Only include this field if a more detailed explanation is really relevant**.

Full example:

```
fix(api): ignore duplicate webhook events for 48 hours

The provider can retry webhooks for up to 48 hours. Our one-hour
deduplication window let late retries send duplicate receipts. Keep
processed event IDs for the full retry window so each provider event
triggers a receipt at most once during that window.
```

## More Guidelines

- Avoid commits that combine multiple unrelated changes. Each commit should represent a single logical change.
