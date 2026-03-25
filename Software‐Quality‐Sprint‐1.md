# Software Quality – Sprint 1

## Naming Standards

The project follows the official standards recommended by the JavaScript, React, and Node.js communities:

| Element | Standard | Example |
|--------|----------|---------|
| **React Components** | PascalCase | `WorkoutForm.jsx`, `Navbar.jsx`, `ProfileForm.jsx` |
| **Variables and Functions** | camelCase | `getWorkouts()`, `handleLogout()`, `authHeader` |
| **Global Constants** | UPPER_SNAKE_CASE | `SECRET`, `TABLE_NAME`, `WORKOUT_TYPES` |
| **Service/Utils Files** | camelCase | `api.js`, `dynamoClient.js`, `password.js` |
| **Lambda Files** | camelCase | `createWorkout.js`, `register.js`, `updateProfile.js` |
| **Folders** | kebab-case / camelCase | `lambdas/auth/`, `vite-project/` |

**Justification:** The project follows community standards (Airbnb Style Guide) and official React naming conventions. This ensures consistency, readability, and facilitates onboarding for new developers.

**References:**
- [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
- [React – Thinking in React](https://react.dev/learn/thinking-in-react)
- [Node.js Best Practices](https://github.com/goldbergyoni/nodebestpractices)

---

## Static Code Analysis

### Tool: ESLint

The frontend project uses **ESLint** as a static code analysis tool, configured in `eslint.config.js`.

### Enabled Plugins

| Plugin | Purpose |
|--------|---------|
| `@eslint/js` (recommended mode) | Base JavaScript rules — detects common errors, unused variables, etc. |
| `eslint-plugin-react-hooks` | Validates correct usage of React hooks (`useEffect`, `useState`, etc.) |
| `eslint-plugin-react-refresh` | Ensures compatibility with Vite Fast Refresh |

### Custom Rule Added

```js
'no-unused-vars': ['error', { varsIgnorePattern: '^[A-Z_]' }]