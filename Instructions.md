# INSTRUCTIONS.md
# Guidelines for GitHub Copilot

## 🚀 Purpose
These instructions help GitHub Copilot understand the rules, coding style, and expectations
for this repository. Copilot should follow these guidelines when generating code, making edits,
creating new files, or performing agent-mode tasks.

---

## 🧱 Code Style Guidelines
- Follow consistent naming conventions:
  - Variables & functions: `camelCase`
  - Classes & components: `PascalCase`
  - Constants: `UPPER_SNAKE_CASE`
- Prefer clear, readable code over clever code.
- Add comments for non-trivial logic.
- Write pure functions where possible.
- Keep functions small and focused on one responsibility.

---

## 🧪 Testing Requirements
- Every new feature must include unit tests.
- Use the existing test framework (`jest` / `pytest` / `xUnit` etc.).
- For bug fixes, add regression tests whenever possible.
- Maintain >80% code coverage.

---

## 📁 Project Structure Rules
- Keep feature-specific logic inside `src/features/<feature-name>/`.
- Shared utilities go in `src/common/`.
- Do not create new folders unless necessary.
- When adding new files:
  - Include a docstring / header comment.
  - Export only what is required.

---

## 🔐 Security & Quality Constraints
- Never hardcode credentials or secrets.
- Prefer environment variables for configuration.
- Validate all input parameters.
- Avoid deprecated APIs or libraries.
- Ensure generated code is free from common vulnerabilities (e.g., SQL injection, XSS).

---

## 🧠 Copilot Behavior Instructions
- When responding to high-level tasks, break work into steps before generating code.
- In Agent Mode:
  - Propose a plan first.
  - Wait for user approval before applying major changes.
  - Only modify files relevant to the request.
- Do not delete or overwrite existing code unless explicitly instructed.
- If a request is ambiguous, ask clarifying questions before acting.

---

## 📦 Dependency Guidelines
- Use minimal dependencies; prefer built-in libraries.
- When adding new packages:
  - Provide a rationale.
  - Update the dependency file (`package.json`, `requirements.txt`, etc.).
  - Include usage examples in comments.

---

## 📝 Documentation Expectations
- For new components or features:
  - Update README and relevant `.md` files.
  - Include examples when updating public APIs.
- Document breaking changes clearly.

---

## 🔍 Review-Friendly Output
When generating or editing code:
- Format code using the project's formatter (`prettier`, `black`, etc.).
- Keep diffs small and clean.
- Group related changes into logical commits (if committing is requested).
- Avoid large refactors unless explicitly asked.

---

## 🙏 Tone & Communication
- Keep responses concise and technical.
- Provide warnings when a requested change may introduce risk.
- When unsure, ask the user instead of assuming.

---

# End of INSTRUCTIONS.md
