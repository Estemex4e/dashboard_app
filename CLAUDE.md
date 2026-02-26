# Dashboard App

A React-based dashboard application bootstrapped with Create React App.

## Project Structure

```
dashboard_app/
├── public/              # Static assets
├── src/
│   ├── App.js           # Root application component
│   ├── App.test.js      # App component tests
│   ├── index.js         # Application entry point
│   └── Python/          # Python scripts
│       └── Connect_To_Chase.py
├── .claude/
│   ├── hooks/
│   │   └── session-start.sh   # SessionStart hook (installs dependencies)
│   └── settings.json          # Claude Code settings
├── package.json
└── CLAUDE.md
```

## Tech Stack

- **Framework**: React 18 (Create React App)
- **Testing**: Jest + React Testing Library
- **Linting**: ESLint (react-app config)
- **Package Manager**: npm

## Common Commands

```bash
# Install dependencies
npm install

# Start development server
npm start

# Run tests (single run, no watch)
npm test -- --watchAll=false

# Run a single test file
npm test -- --watchAll=false src/App.test.js

# Build for production
npm run build

# Lint (via react-scripts)
npx eslint src/App.js
```

## Development Notes

- The linter is configured via the `eslintConfig` field in `package.json`, extending `react-app` and `react-app/jest`.
- Tests use `@testing-library/react` and `@testing-library/jest-dom`.
- The `src/Python/` directory contains auxiliary Python scripts.

## Session Start Hook

A `SessionStart` hook is configured at `.claude/hooks/session-start.sh` that automatically runs `npm install` when starting a remote Claude Code on the web session. This ensures all dependencies are available before work begins.
