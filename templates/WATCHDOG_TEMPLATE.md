# Project Watchdog Rules

This file defines the hard mandates and architectural constraints for this project. The **Watch Dog** skill uses these rules to validate agent actions in real-time.

## 🛡️ Hard Mandates
*List non-negotiable rules here. Use imperative language.*
- **Mandate 1**: (e.g., "All database queries for readonly operations MUST use `.AsNoTracking()`.")
- **Mandate 2**: (e.g., "Never commit secrets or hardcoded API keys; use environment variables.")

## 🚫 Prohibited Patterns
*List specific anti-patterns or libraries that should be avoided.*
- **Pattern 1**: (e.g., "Avoid using `ViewBag` or `ViewData`; prefer strongly-typed ViewModels.")
- **Pattern 2**: (e.g., "Do not use `inline-styles` in React components; use CSS Modules.")

## 🏗️ Architectural Constraints
*Define boundaries and structural rules.*
- **Constraint 1**: (e.g., "Controllers must NOT contain business logic; delegate to the Service layer.")
- **Constraint 2**: (e.g., "Utility functions belong in `src/utils/`, not in component files.")

## 🧪 Testing Standards
*Specific requirements for verification.*
- **Rule 1**: (e.g., "Every new feature must include at least one unit test.")
- **Rule 2**: (e.g., "Use `Moq` for dependency injection in tests.")

## 📝 Naming Conventions
- **Naming 1**: (e.g., "Interface names must start with a capital `I`.")
- **Naming 2**: (e.g., "Async methods must end with the suffix `Async`.")

## 📚 External References
*List paths to other documents the Watch Dog should load and respect.*
- **Business Logic**: `docs/business-logic.md`
- **Conventions**: `docs/conventions.md`
- **API Specs**: `docs/api-spec.json`
