# Contributing to the Project

🎉 Welcome to **SegFault**!

This document provides guidelines to help maintain a clear and efficient workflow for all contributors. Please read and follow these guidelines when contributing to the repository. 🚀

---

## Branch Naming Convention

🌟 We use a consistent branch naming structure to ensure clarity and organization. Below is the naming convention for different types of branches:

| **Branch Type**    | **Format**                           | **Branch Origin**       | **Description**                                                                 |
|---------------------|---------------------------------------|--------------------------|---------------------------------------------------------------------------------|
| **Main**           | `main`                               | - (root branch)          | Stable branch containing production-ready code.                                 |
| **Development**    | `dev`                                | `main`                   | Central branch for integrating ongoing development.                            |
| **Feature**        | `feature/<user>/<short-description>` | `dev`                    | For developing new features or enhancements.                                   |
| **Fix**            | `fix/<user>/<short-description>`     | `dev`                    | For resolving non-critical bugs or issues.                                     |
| **Hotfix**         | `hotfix/<short-description>`         | `main`                   | For addressing critical issues in production.                                  |
| **Chore**          | `chore/<user>/<short-description>`   | `dev`                    | For refactoring, dependency updates, or other minor tasks.                     |
| **Release**        | `release/<version>`                  | `dev`                    | Used to prepare code for production deployment.                                |
| **Experimental**   | `experiment/<short-description>`     | `dev` or independent     | For testing new ideas or proof-of-concept implementations.                     |


### As we are working on a monorepo, please make sure you include `frontend` or `backend` as a part of the ancillary branch name

### Examples
- `feature/john/frontend-add-login` - A feature branch for adding a login system. ✨
- `fix/sara/frontend-password-reset-form-bug` - A bug fix for a frontend issue. 🐛
- `hotfix/takrim/backend-security-patch` - A critical hotfix for a security vulnerability. 🔒
- `chore/pronab/frontend-update-dependencies` - A branch for updating dependencies. 🔄
- `release/v1.0.0` - A branch for preparing the `v1.0.0` release. 📦

#### Sometimes adding repo identifier (`frontend` or `backend`) may not make sense. You can omit repo identifier in such cases. Examples are - modifying github workflow, updating Dockerfile or as such.

### General Rules
1. **Use lowercase letters** and hyphens (`-`) for readability. 📖
2. **Keep names concise**, but descriptive enough to understand the purpose. ✏️
3. For **features, fixes, and chores**, include the team member's name or initials for ownership clarity. 🧑‍🤝‍🧑

---

## Commit Messages

📝 Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification for writing commit messages:

### Format
```plaintext
<type>(<scope>): <short-description>

<body>

<footer>
```

### Types
- **feat**: A new feature.
- **fix**: A bug fix.
- **docs**: Documentation updates.
- **style**: Code style changes (formatting, no code logic changes).
- **refactor**: Code refactoring (neither a fix nor a feature).
- **test**: Adding or updating tests.
- **chore**: Maintenance tasks (build processes, dependency updates).

### Examples
- `feat(auth): add OAuth2 support` 🌐
- `fix(ui): resolve login button alignment issue` ✅
- `chore(deps): update all frontend dependencies` 🔧

---

## Pull Request Guidelines

🚦 1. **Base Branch:**
   - Feature and fix branches should be merged into `dev`. 🌱
   - Hotfix branches should be merged into `main` (and backported to `dev`). 🔄

2. **Branch Up-to-Date:**
   - Ensure your branch is up-to-date with the target branch before creating a pull request. 📤
   - Resolve conflicts locally if needed. 🛠️

3. **Pull Request Title:**
   Use the following format for pull request titles:
   ```plaintext
   <type>(<scope>): <short-description>
   ```
   Examples:
   - `feat(auth): implement user registration` 🛂
   - `fix(api): handle missing parameters in payment endpoint` 💳

4. **Description:**
   - Provide a clear and concise summary of the changes. 🧾
   - Reference related issues or tasks using keywords like `Fixes #123` or `Closes #456`. 🔗

5. **Code Review:**
   - All pull requests require at least one reviewer approval. 👀
   - Address feedback promptly. 📨

---

## Code Style and Linting

[TBD]

---

## Testing

🧪 1. **Write Tests:**
   - Ensure all new features or bug fixes include adequate test coverage. 📊

2. **Run Tests Locally:**
   - Run all tests locally before pushing changes to verify functionality. 🖥️

3. **Continuous Integration:**
   - Ensure that your changes pass all CI checks before merging. ✅

---

## Versioning and Releases

📌 1. **Semantic Versioning:**
   - Follow Semantic Versioning (`MAJOR.MINOR.PATCH`). 🔢
   - Increment versions based on the nature of the change:
     - **MAJOR:** Incompatible API changes. 🚨
     - **MINOR:** Backward-compatible new features. ✨
     - **PATCH:** Backward-compatible bug fixes. 🐛

2. **Tagging:**
   - Use Git tags for releases: `v1.0.0`, `v1.0.1`, etc. 🏷️

---

## Communication

💬 1. **Issues:**
   - Use GitHub Issues to report bugs, request features, or discuss improvements. 🐞

2. **Discussions:**
   - [TBD]