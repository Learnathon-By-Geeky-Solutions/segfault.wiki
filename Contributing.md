<html><head></head><body><h1>Contributing to the Project</h1>
<p>🎉 Welcome to <strong>SegFault<strong>! This document provides guidelines to help maintain a clear and efficient workflow for all contributors. Please read and follow these guidelines when contributing to the repository. 🚀</p>
<hr>
<h2>Branch Naming Convention</h2>
<p>🌟 We use a consistent branch naming structure to ensure clarity and organization. Below is the naming convention for different types of branches:</p>

Branch Type | Format | Branch Origin | Description
-- | -- | -- | --
Main | main | - (root branch) | Stable branch containing production-ready code.
Development | dev | main | Central branch for integrating ongoing development.
Feature | feature/<user>/<short-description> | dev | For developing new features or enhancements.
Fix | fix/<user>/<short-description> | dev | For resolving non-critical bugs or issues.
Hotfix | hotfix/<short-description> | main | For addressing critical issues in production.
Chore | chore/<user>/<short-description> | dev | For refactoring, dependency updates, or other minor tasks.
Release | release/<version> | dev | Used to prepare code for production deployment.
Experimental | experiment/<short-description> | dev or independent | For testing new ideas or proof-of-concept implementations.


<h3>Examples</h3>
<ul>
<li><code inline="">feature/john/add-login</code> - A feature branch for adding a login system. ✨</li>
<li><code inline="">fix/sara/frontend-bug</code> - A bug fix for a frontend issue. 🐛</li>
<li><code inline="">hotfix/security-patch</code> - A critical hotfix for a security vulnerability. 🔒</li>
<li><code inline="">chore/update-dependencies</code> - A branch for updating dependencies. 🔄</li>
<li><code inline="">release/v1.0.0</code> - A branch for preparing the <code inline="">v1.0.0</code> release. 📦</li>
</ul>
<h3>General Rules</h3>
<ol>
<li><strong>Use lowercase letters</strong> and hyphens (<code inline="">-</code>) for readability. 📖</li>
<li><strong>Keep names concise</strong>, but descriptive enough to understand the purpose. ✏️</li>
<li>For <strong>features, fixes, and chores</strong>, include the team member's name or initials for ownership clarity. 🧑‍🤝‍🧑</li>
</ol>
<hr>
<h2>Commit Messages</h2>
<p>📝 Follow the <a href="https://www.conventionalcommits.org/">Conventional Commits</a> specification for writing commit messages:</p>
<h3>Format</h3>
<pre><code class="language-plaintext">&lt;type&gt;(&lt;scope&gt;): &lt;short-description&gt;

&lt;body&gt;

&lt;footer&gt;
</code></pre>
<h3>Types</h3>
<ul>
<li><strong>feat</strong>: A new feature.</li>
<li><strong>fix</strong>: A bug fix.</li>
<li><strong>docs</strong>: Documentation updates.</li>
<li><strong>style</strong>: Code style changes (formatting, no code logic changes).</li>
<li><strong>refactor</strong>: Code refactoring (neither a fix nor a feature).</li>
<li><strong>test</strong>: Adding or updating tests.</li>
<li><strong>chore</strong>: Maintenance tasks (build processes, dependency updates).</li>
</ul>
<h3>Examples</h3>
<ul>
<li><code inline="">feat(auth): add OAuth2 support</code> 🌐</li>
<li><code inline="">fix(ui): resolve login button alignment issue</code> ✅</li>
<li><code inline="">chore(deps): update all frontend dependencies</code> 🔧</li>
</ul>
<hr>
<h2>Pull Request Guidelines</h2>
<p>🚦 1. <strong>Base Branch:</strong></p>
<ul>
<li>Feature and fix branches should be merged into <code inline="">dev</code>. 🌱</li>
<li>Hotfix branches should be merged into <code inline="">main</code> (and backported to <code inline="">dev</code>). 🔄</li>
</ul>
<ol start="2">
<li>
<p><strong>Branch Up-to-Date:</strong></p>
<ul>
<li>Ensure your branch is up-to-date with the target branch before creating a pull request. 📤</li>
<li>Resolve conflicts locally if needed. 🛠️</li>
</ul>
</li>
<li>
<p><strong>Pull Request Title:</strong>
Use the following format for pull request titles:</p>
<pre><code class="language-plaintext">&lt;type&gt;(&lt;scope&gt;): &lt;short-description&gt;
</code></pre>
<p>Examples:</p>
<ul>
<li><code inline="">feat(auth): implement user registration</code> 🛂</li>
<li><code inline="">fix(api): handle missing parameters in payment endpoint</code> 💳</li>
</ul>
</li>
<li>
<p><strong>Description:</strong></p>
<ul>
<li>Provide a clear and concise summary of the changes. 🧾</li>
<li>Reference related issues or tasks using keywords like <code inline="">Fixes #123</code> or <code inline="">Closes #456</code>. 🔗</li>
</ul>
</li>
<li>
<p><strong>Code Review:</strong></p>
<ul>
<li>All pull requests require at least one reviewer approval. 👀</li>
<li>Address feedback promptly. 📨</li>
</ul>
</li>
</ol>
<hr>
<h2>Code Style and Linting</h2>
<p>🎨 1. <strong>Follow Coding Standards:</strong></p>
<ul>
<li>Use the project-defined coding style guidelines. 📏</li>
<li>Run the linter before pushing changes. 🛡️</li>
</ul>
<ol start="2">
<li><strong>Pre-Commit Hooks:</strong>
<ul>
<li>Use pre-commit hooks (if configured) to ensure code quality and formatting. 🧹</li>
</ul>
</li>
</ol>
<hr>
<h2>Testing</h2>
<p>🧪 1. <strong>Write Tests:</strong></p>
<ul>
<li>Ensure all new features or bug fixes include adequate test coverage. 📊</li>
</ul>
<ol start="2">
<li>
<p><strong>Run Tests Locally:</strong></p>
<ul>
<li>Run all tests locally before pushing changes to verify functionality. 🖥️</li>
</ul>
</li>
<li>
<p><strong>Continuous Integration:</strong></p>
<ul>
<li>Ensure that your changes pass all CI checks before merging. ✅</li>
</ul>
</li>
</ol>
<hr>
<h2>Versioning and Releases</h2>
<p>📌 1. <strong>Semantic Versioning:</strong></p>
<ul>
<li>Follow Semantic Versioning (<code inline="">MAJOR.MINOR.PATCH</code>). 🔢</li>
<li>Increment versions based on the nature of the change:
<ul>
<li><strong>MAJOR:</strong> Incompatible API changes. 🚨</li>
<li><strong>MINOR:</strong> Backward-compatible new features. ✨</li>
<li><strong>PATCH:</strong> Backward-compatible bug fixes. 🐛</li>
</ul>
</li>
</ul>
<ol start="2">
<li><strong>Tagging:</strong>
<ul>
<li>Use Git tags for releases: <code inline="">v1.0.0</code>, <code inline="">v1.0.1</code>, etc. 🏷️</li>
</ul>
</li>
</ol>
<hr>
<h2>Communication</h2>
<p>💬 1. <strong>Issues:</strong></p>
<ul>
<li>Use GitHub Issues to report bugs, request features, or discuss improvements. 🐞</li>
</ul>
<ol start="2">
<li><strong>Discussions:</strong>
<ul>
<li>Use GitHub Discussions (if enabled) for broader conversations. 🗣️</li>
</ul>
</li>
</ol>
<hr>
<p>🌟 By following these guidelines, we can ensure a smooth development process and maintain high code quality. Thank you for contributing! 🙏</p></body></html># Contributing to the Project

🎉 Welcome to the project! This document provides guidelines to help maintain a clear and efficient workflow for all contributors. Please read and follow these guidelines when contributing to the repository. 🚀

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

### Examples
- `feature/john/add-login` - A feature branch for adding a login system. ✨
- `fix/sara/frontend-bug` - A bug fix for a frontend issue. 🐛
- `hotfix/security-patch` - A critical hotfix for a security vulnerability. 🔒
- `chore/update-dependencies` - A branch for updating dependencies. 🔄
- `release/v1.0.0` - A branch for preparing the `v1.0.0` release. 📦

### General Rules
1. **Use lowercase letters** and hyphens (`-`) for readability. 📖
2. **Keep names concise**, but descriptive enough to understand the purpose. ✏️
3. For **features, fixes, and chores**, include the team member's name or initials for ownership clarity. 🧑‍🤝‍🧑

---

## Commit Messages

📝 Follow the [[Conventional Commits](https://www.conventionalcommits.org/)](https://www.conventionalcommits.org/) specification for writing commit messages:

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
   - Use GitHub Discussions (if enabled) for broader conversations. 🗣️

---

🌟 By following these guidelines, we can ensure a smooth development process and maintain high code quality. Thank you for contributing! 🙏