# AGENTS.md

Instructions for AI coding agents working in this Vue 3 + Vite project.

These instructions apply throughout the repository unless a more specific `AGENTS.md` in a subdirectory overrides them. The existing codebase is the source of truth: inspect it before making assumptions about folder names, scripts, dependencies, or conventions.

## 1. Project stack

This project uses:

- Vue 3
- Vite
- Composition API
- Fetch API for HTTP requests
- Pinia for application state management
- Vitest for unit/component tests
- Cypress for end-to-end tests
- Tailwind CSS for styling

Use the versions and configuration already installed in the repository. Do not upgrade or replace tools unless the task requires it.

## 2. Inspect before changing

Before implementing a task:

1. Read `package.json` and the lockfile to identify the package manager, scripts, and installed dependency versions.
2. Inspect `src/` and the existing organization of components, views/pages, composables, stores, services, utilities, and types.
3. Review `vite.config.*`, `tsconfig*.json`, ESLint and formatter configuration, Tailwind configuration or CSS entry points, and test configuration.
4. Inspect existing router, Pinia stores, Fetch/API utilities, and similar features before creating new patterns.
5. Check for nested `AGENTS.md` files and follow all instructions that apply to the files being changed.

Do not assume a script, package, alias, plugin, or directory exists until you have verified it.

## 3. General engineering principles

- Make focused, minimal changes that solve the requested problem.
- Preserve existing behavior and public interfaces unless the task explicitly requires a change.
- Follow established naming, file organization, formatting, and architectural conventions.
- Prefer readable, maintainable code over clever or overly abstract solutions.
- Avoid duplicated logic, premature optimization, unnecessary dependencies, and speculative refactoring.
- Keep components and functions cohesive and reasonably small.
- Remove unused imports, dead code, debug statements, and temporary workarounds introduced by your changes.
- Do not silently change API contracts, route behavior, persisted state formats, or user-facing behavior.
- Do not reformat unrelated files.

## 4. Vue 3 conventions

- Use Vue 3 Composition API and `<script setup>` for new components, unless the surrounding code follows a different established pattern.
- Use Single-File Components (`.vue`) consistently with the existing project.
- Declare component props and emitted events explicitly. With TypeScript, prefer `defineProps<T>()` and `defineEmits<T>()` where appropriate.
- Treat props as immutable. Emit events or expose deliberate APIs rather than mutating props.
- Use `computed()` for derived reactive values; do not use a watcher when a computed value or direct event handler is clearer.
- Use `watch()` and `watchEffect()` only when reacting to side effects or external state changes.
- Keep templates declarative. Move non-trivial logic into script functions or computed properties.
- Use stable identifiers for `v-for` keys; avoid array indexes when records have stable IDs.
- Use slots for reusable components that need flexible content composition.
- Use template refs and Vue lifecycle hooks for DOM-related behavior. Avoid unnecessary direct DOM manipulation.
- Clean up manually registered listeners, subscriptions, timers, and other side effects when their lifecycle ends.
- Use composables for reusable stateful logic. Keep composables focused and name them with the `use` prefix.
- Avoid deeply nested ternaries and overly complex template expressions.

## 5. TypeScript

If the project uses TypeScript:

- Follow the existing TypeScript configuration and strictness settings.
- Add clear types for component props/emits, Pinia state, composable contracts, API responses, and non-obvious data structures.
- Prefer precise types over `any`. Use `unknown` for values that require validation or narrowing.
- Model optional and nullable values explicitly and handle them safely.
- Avoid unsafe type assertions and non-null assertions unless justified by a verified invariant.
- Keep API response types distinct from UI-specific view models when that improves clarity.
- Do not weaken TypeScript settings to bypass errors.

If a particular area is JavaScript, follow its existing conventions rather than converting files to TypeScript without a requirement.

## 6. Components and project organization

- Reuse existing components and composables before creating new ones.
- Keep page-level components responsible for coordinating page content; move reusable UI and logic into appropriate modules.
- Keep API request logic out of presentational components where the project already uses a service/composable layer.
- Use clear, consistent names that describe a component's purpose.
- Avoid creating generic abstractions for one-off behavior unless reuse or complexity justifies them.
- Keep imports organized according to the project's existing conventions and aliases.
- Do not invent a new folder structure when the repository already has an established one.

## 7. Pinia state management

- Use the existing Pinia setup and store organization.
- Define stores with the project's established Pinia style (Options Store or Setup Store); do not mix styles without a reason.
- Keep shared application state in Pinia and local, temporary component state inside components.
- Keep store actions focused on state-related operations and application workflows.
- Avoid duplicating server data across multiple stores without a clear reason.
- Do not mutate store state indirectly through unrelated modules; use store actions or the established store pattern.
- Handle loading, success, empty, and error states consistently.
- Be deliberate about persistence. Do not persist tokens or sensitive data in local storage unless the project's authentication/security design explicitly requires it.
- Avoid circular dependencies between stores. Extract shared logic into a composable or service when appropriate.

## 8. Fetch API and data handling

- Use the Fetch API and the project's existing API/service utilities. Do not introduce Axios or another HTTP client unless explicitly requested.
- Centralize shared request configuration and repeated behavior when the project already has, or clearly needs, a shared API layer.
- Use the configured base URL and environment-variable conventions; do not hard-code environment-specific endpoints.
- Check `response.ok` because `fetch()` does not reject solely for HTTP error status codes.
- Handle network errors, non-success HTTP responses, empty responses (such as `204 No Content`), and JSON parsing failures appropriately.
- Set request headers and body formats deliberately. Do not send a JSON body without the appropriate content type.
- Pass an `AbortSignal` when cancellation is useful, and clean up or abort obsolete requests where appropriate.
- Avoid race conditions when multiple requests can update the same view or store.
- Validate and narrow external data at appropriate boundaries instead of blindly trusting response payloads.
- Do not log credentials, access tokens, personal information, or other sensitive values.
- Never put private credentials or server-only secrets in Vite-exposed environment variables. Variables exposed to client code (commonly those prefixed with `VITE_`) must be treated as public.
- Client-side validation improves UX but is not a substitute for server-side validation and authorization.

## 9. Tailwind CSS and accessibility

- Use the Tailwind CSS version and setup already installed in the repository.
- Prefer existing design tokens, theme configuration, and shared component styles over arbitrary one-off values.
- Follow the project's established approach for responsive breakpoints, dark mode, and class organization.
- Keep class lists readable. Extract repeated styling into an existing shared component or an established project pattern when appropriate.
- Avoid adding a second styling framework or unnecessary custom CSS.
- Use semantic HTML elements and accessible names for controls.
- Ensure interactive elements are keyboard accessible and have visible focus states.
- Associate form controls with labels and provide clear validation/error feedback.
- Supply meaningful alternative text for informative images; use empty alt text for decorative images.
- Do not use clickable `div` or `span` elements when a `<button>` or `<a>` is appropriate.
- Check responsive behavior at the project's supported viewport sizes.

## 10. Routing and navigation

- Follow the router configuration and route conventions already present in the project.
- Use Vue Router components and APIs for in-app navigation rather than manually changing `window.location`.
- Keep route names, paths, lazy-loading patterns, and route metadata consistent with existing routes.
- Implement authentication and authorization guards according to the existing security model.
- Do not treat hidden UI or client-side route guards as a substitute for server-side authorization.
- Handle invalid route parameters and missing records gracefully.

## 11. Testing: Vitest and Cypress

### Vitest

- Use Vitest for unit and component-level tests, following the repository's existing test setup.
- Add or update tests when changing meaningful business logic, composables, stores, components, utilities, or edge-case behavior.
- Prefer testing observable behavior and outcomes rather than private implementation details.
- Cover relevant success, failure, empty, loading, and boundary cases.
- Mock network requests and external dependencies at appropriate boundaries.
- Keep tests deterministic; avoid dependence on real services, current time, or execution order unless explicitly required.

### Cypress

- Use Cypress for end-to-end tests of important user flows and integration behavior.
- Follow existing Cypress folder, fixture, command, and selector conventions.
- Prefer stable selectors such as accessible roles/names or project-approved `data-*` attributes.
- Avoid brittle selectors tied to styling, DOM nesting, or incidental text.
- Keep tests independent and clean up test data or state where appropriate.
- Do not make end-to-end tests depend on production services or real user data.

### Running checks

- Inspect `package.json` and test configuration to determine the actual commands.
- Run the most relevant available checks after changes: lint, type-check, Vitest, Cypress, and production build as applicable.
- Run targeted tests first when appropriate, then broader checks when practical.
- Never claim a check passed unless it was actually run and completed successfully.
- If a check cannot be run, report that clearly and explain why.

## 12. Vite, environment variables, and configuration

- Follow the existing Vite configuration, aliases, plugins, and build conventions.
- Use the project's environment-variable naming conventions.
- Treat all `VITE_*` variables as public because they may be embedded in the client bundle.
- Never commit real secrets, credentials, or local environment files.
- Update example environment files with clearly fake placeholder values when needed.
- Keep configuration changes narrow and avoid weakening lint, type-check, or build safeguards.
- Do not manually edit lockfiles; use the package manager already used by the repository.

## 13. Git and repository safety

- Preserve uncommitted work and unrelated user changes.
- Do not use destructive commands such as `git reset --hard`, `git clean -fd`, or force-push unless explicitly authorized.
- Do not create commits, push branches, merge branches, or open pull requests unless requested.
- Keep changes scoped to the task and inspect the final diff for accidental edits.
- Do not overwrite user-authored files or configuration without first understanding their purpose.

## 14. Handling unclear requirements

- Make conservative assumptions when the task can safely proceed.
- Ask a concise clarification when missing information could materially affect architecture, security, data integrity, or user-visible behavior.
- Do not invent API contracts, business rules, design specifications, or credentials.
- State important assumptions and any remaining limitations in the final response.

## 15. Completion summary

When a task is complete, provide a concise summary that includes:

- What changed and why.
- The important files or areas modified.
- Tests and checks actually run, with their outcomes.
- Any checks not run and the reason.
- Any assumptions, known limitations, or follow-up work.
