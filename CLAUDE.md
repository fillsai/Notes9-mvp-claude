# CLAUDE.md - AI Assistant Guide for Notes9 MVP

## Project Overview

**Project Name:** Notes9 MVP
**Repository:** fillsai/Notes9-mvp-claude
**Purpose:** A minimum viable product for a modern note-taking application

This document serves as a comprehensive guide for AI assistants (like Claude) working on this codebase. It outlines the project structure, development workflows, coding conventions, and best practices to follow.

---

## Repository Structure

### Expected Directory Layout

```
Notes9-mvp-claude/
├── .git/                   # Git version control
├── .github/                # GitHub workflows and configurations
│   └── workflows/          # CI/CD workflows
├── src/                    # Source code
│   ├── components/         # UI components
│   ├── pages/             # Page components/routes
│   ├── services/          # Business logic and API calls
│   ├── utils/             # Utility functions
│   ├── hooks/             # Custom React hooks (if React)
│   ├── types/             # TypeScript type definitions
│   └── config/            # Configuration files
├── public/                # Static assets
├── tests/                 # Test files
│   ├── unit/              # Unit tests
│   ├── integration/       # Integration tests
│   └── e2e/              # End-to-end tests
├── docs/                  # Documentation
├── scripts/               # Build and utility scripts
├── package.json           # Node.js dependencies and scripts
├── tsconfig.json          # TypeScript configuration
├── .env.example           # Environment variable template
├── .gitignore            # Git ignore rules
├── README.md             # Project documentation
└── CLAUDE.md             # This file

```

---

## Development Workflow

### Getting Started

1. **Initial Setup**
   ```bash
   # Install dependencies
   npm install
   # or
   yarn install
   # or
   pnpm install

   # Copy environment variables
   cp .env.example .env

   # Start development server
   npm run dev
   ```

2. **Before Making Changes**
   - Always pull latest changes from the main branch
   - Create a new feature branch following the naming convention
   - Understand the feature/bug you're working on

3. **Development Process**
   - Write code following the project conventions
   - Write tests for new features
   - Run linters and formatters
   - Test your changes locally
   - Commit with descriptive messages

4. **Submitting Changes**
   - Push to your feature branch
   - Create a pull request with a clear description
   - Address review comments

### Branch Naming Convention

```
feature/<descriptive-name>    # New features
bugfix/<issue-description>    # Bug fixes
hotfix/<critical-fix>         # Critical production fixes
refactor/<what-is-refactored> # Code refactoring
docs/<documentation-update>   # Documentation changes
test/<test-description>       # Test additions/updates
claude/<session-id>           # AI-assisted development branches
```

---

## Code Conventions and Standards

### General Principles

1. **Code Quality**
   - Write clean, readable, and maintainable code
   - Follow DRY (Don't Repeat Yourself) principle
   - Keep functions small and focused on a single responsibility
   - Use meaningful variable and function names

2. **TypeScript Usage**
   - Use TypeScript for type safety
   - Define interfaces for data structures
   - Avoid `any` type unless absolutely necessary
   - Use strict mode configuration

3. **File Organization**
   - One component per file
   - Group related files in the same directory
   - Use index files for clean imports
   - Keep file names descriptive and consistent

### Naming Conventions

```typescript
// Files
ComponentName.tsx          // React components (PascalCase)
utilityFunction.ts         // Utilities and helpers (camelCase)
types.ts                   // Type definitions
constants.ts               // Constants
index.ts                   // Barrel exports

// Code
const variableName = ...;  // Variables (camelCase)
function functionName() {} // Functions (camelCase)
class ClassName {}         // Classes (PascalCase)
interface IUserData {}     // Interfaces (PascalCase with I prefix)
type UserType = ...;       // Types (PascalCase)
enum Status {}            // Enums (PascalCase)
const CONSTANT_VALUE = ... // Constants (UPPER_SNAKE_CASE)
```

### Code Style

- **Indentation:** 2 spaces
- **Quotes:** Single quotes for strings (configurable)
- **Semicolons:** Use semicolons
- **Trailing commas:** Use in multiline objects/arrays
- **Line length:** Maximum 100 characters (soft limit)
- **Comments:** Use JSDoc for functions, inline comments for complex logic

### Component Structure (React Example)

```typescript
// imports
import React, { useState, useEffect } from 'react';
import { SomeType } from './types';

// interfaces/types
interface ComponentProps {
  title: string;
  onAction: () => void;
}

// component
export const ComponentName: React.FC<ComponentProps> = ({ title, onAction }) => {
  // hooks
  const [state, setState] = useState<string>('');

  // effects
  useEffect(() => {
    // effect logic
  }, []);

  // handlers
  const handleClick = () => {
    // handler logic
  };

  // render helpers
  const renderContent = () => {
    // render logic
  };

  // main render
  return (
    <div>
      {/* component JSX */}
    </div>
  );
};
```

---

## AI Assistant Guidelines

### When Working on This Project

1. **Always Read Before Writing**
   - Use the Read tool to examine existing code before making changes
   - Understand the context and patterns already in place
   - Check for similar implementations elsewhere in the codebase

2. **Use Appropriate Tools**
   - **Glob:** Find files by pattern
   - **Grep:** Search for code patterns
   - **Read:** Read file contents
   - **Edit:** Modify existing files
   - **Write:** Create new files (only when necessary)
   - **Bash:** Run commands, tests, builds
   - **Task:** For complex multi-step operations

3. **Task Planning**
   - Use TodoWrite to break down complex tasks
   - Mark tasks as in_progress when starting
   - Mark as completed immediately after finishing
   - Keep the user informed of progress

4. **Code Changes**
   - Prefer editing existing files over creating new ones
   - Maintain consistency with existing code style
   - Add appropriate error handling
   - Include relevant comments for complex logic
   - Write tests for new functionality

5. **Security Considerations**
   - Never commit sensitive data (.env files, API keys, passwords)
   - Validate user inputs
   - Sanitize data before rendering or storing
   - Follow OWASP security guidelines
   - Check for common vulnerabilities:
     - XSS (Cross-Site Scripting)
     - SQL Injection
     - CSRF (Cross-Site Request Forgery)
     - Authentication/Authorization issues

6. **Testing Requirements**
   - Write unit tests for utility functions
   - Write integration tests for features
   - Run existing tests before committing
   - Ensure all tests pass before pushing

7. **Git Workflow**
   - Work on the specified claude/* branch
   - Write clear, descriptive commit messages
   - Use conventional commit format:
     ```
     feat: add new note creation feature
     fix: resolve save button not responding
     refactor: simplify note filtering logic
     docs: update API documentation
     test: add unit tests for note service
     ```
   - Push to origin with: `git push -u origin <branch-name>`
   - Only push to claude/* branches unless explicitly instructed

8. **Error Handling**
   - Always implement proper error handling
   - Log errors appropriately
   - Provide user-friendly error messages
   - Handle edge cases

9. **Performance**
   - Consider performance implications
   - Optimize expensive operations
   - Use memoization where appropriate
   - Lazy load components when beneficial

10. **Documentation**
    - Update relevant documentation when making changes
    - Add JSDoc comments to functions
    - Keep README.md up to date
    - Document complex algorithms or business logic

---

## Testing and Quality Standards

### Testing Strategy

1. **Unit Tests**
   - Test individual functions and components in isolation
   - Aim for high code coverage (>80%)
   - Mock external dependencies
   - Use descriptive test names

2. **Integration Tests**
   - Test feature workflows
   - Test component interactions
   - Test API integrations

3. **E2E Tests**
   - Test critical user journeys
   - Test on multiple browsers if applicable
   - Automate regression testing

### Running Tests

```bash
# Run all tests
npm test

# Run tests in watch mode
npm test -- --watch

# Run tests with coverage
npm test -- --coverage

# Run specific test file
npm test -- path/to/test.spec.ts

# Run linter
npm run lint

# Run linter with auto-fix
npm run lint:fix

# Run type checking
npm run type-check

# Run formatter
npm run format
```

### Quality Checklist

Before committing code, ensure:
- [ ] All tests pass
- [ ] Linter shows no errors
- [ ] TypeScript compilation succeeds
- [ ] Code is properly formatted
- [ ] No console.log statements (unless intentional)
- [ ] No commented-out code
- [ ] Documentation is updated
- [ ] Sensitive data is not included

---

## Common Tasks and Commands

### Development Commands

```bash
# Start development server
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview

# Run all quality checks
npm run check

# Install new dependency
npm install <package-name>

# Install dev dependency
npm install -D <package-name>

# Update dependencies
npm update
```

### Git Commands

```bash
# Check status
git status

# Stage changes
git add .

# Commit changes
git commit -m "feat: descriptive message"

# Push to remote
git push -u origin <branch-name>

# Pull latest changes
git pull origin <branch-name>

# Create new branch
git checkout -b <branch-name>

# View commit history
git log --oneline -10

# View changes
git diff
```

---

## Project-Specific Conventions

### Notes Application Features

This is a note-taking application. Key features may include:

1. **Note Management**
   - Create, read, update, delete notes
   - Rich text editing
   - Note categorization/tagging
   - Search and filter functionality

2. **Data Management**
   - Local storage or database integration
   - Data persistence
   - Export/import functionality
   - Sync capabilities (if applicable)

3. **User Interface**
   - Responsive design
   - Intuitive navigation
   - Accessibility (WCAG compliance)
   - Dark mode support (optional)

### API Conventions (if applicable)

```typescript
// API response structure
interface ApiResponse<T> {
  success: boolean;
  data?: T;
  error?: string;
  message?: string;
}

// Error handling
try {
  const response = await api.getNotes();
  if (response.success) {
    // handle success
  }
} catch (error) {
  // handle error
}
```

### State Management

- Use appropriate state management solution (Context API, Redux, Zustand, etc.)
- Keep state as close to where it's used as possible
- Lift state up only when necessary
- Use immutable update patterns

---

## Dependencies and Technology Stack

### Core Technologies (Expected)

- **Frontend Framework:** React, Vue, or similar
- **Language:** TypeScript
- **Build Tool:** Vite, Webpack, or similar
- **Package Manager:** npm, yarn, or pnpm
- **Version Control:** Git

### Common Dependencies (May Include)

- **UI Libraries:** Material-UI, Ant Design, Tailwind CSS
- **State Management:** Redux, Zustand, Jotai
- **Routing:** React Router, Vue Router
- **Forms:** React Hook Form, Formik
- **HTTP Client:** Axios, Fetch API
- **Testing:** Jest, Vitest, React Testing Library
- **Linting:** ESLint, Prettier
- **Type Checking:** TypeScript

---

## Troubleshooting

### Common Issues

1. **Dependency Issues**
   ```bash
   # Clear node_modules and reinstall
   rm -rf node_modules package-lock.json
   npm install
   ```

2. **Build Errors**
   ```bash
   # Clear build cache
   npm run clean
   npm run build
   ```

3. **Type Errors**
   ```bash
   # Run type checking
   npm run type-check
   ```

4. **Git Issues**
   ```bash
   # Ensure you're on the correct branch
   git branch

   # Fetch latest changes
   git fetch origin
   ```

---

## Resources and References

### Documentation Links

- Project README: [README.md](./README.md)
- API Documentation: [docs/api.md](./docs/api.md) (if exists)
- Component Library: [docs/components.md](./docs/components.md) (if exists)

### External Resources

- TypeScript Documentation: https://www.typescriptlang.org/docs/
- React Documentation: https://react.dev/ (if using React)
- Git Best Practices: https://git-scm.com/book/en/v2

---

## Contact and Support

For questions or issues:
1. Check existing documentation
2. Search through closed issues/PRs
3. Create a new issue with detailed description
4. Tag relevant team members

---

## Version History

- **v1.0.0** - Initial CLAUDE.md creation for Notes9 MVP project
- Last Updated: 2025-11-15

---

## Notes for AI Assistants

### Critical Reminders

1. **Never commit without explicit user request**
2. **Always work on claude/* branches for AI-assisted development**
3. **Use TodoWrite for complex, multi-step tasks**
4. **Read existing code before making changes**
5. **Run tests before committing**
6. **Follow the project's existing patterns and conventions**
7. **Ask for clarification when requirements are ambiguous**
8. **Be thorough but concise in communication**
9. **Prioritize security and code quality**
10. **Keep the user informed of progress and decisions**

### Best Practices

- **Context Gathering:** Use Explore agent for understanding large codebases
- **Parallel Operations:** Execute independent operations in parallel
- **Error Recovery:** Implement retry logic for network operations
- **Code Review:** Self-review changes before committing
- **Testing:** Always verify functionality before marking tasks complete
- **Documentation:** Update docs alongside code changes

---

**This is a living document.** As the project evolves, update this file to reflect new conventions, patterns, and guidelines. All AI assistants should review this file at the start of each session to ensure alignment with project standards.
