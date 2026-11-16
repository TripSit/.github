# Starting and maintaining a TripSit project

The old [service template](https://github.com/TripSit/template) is retained as an archived reference. Its dependency versions, CI jobs, and deployment configuration are not a supported starting point.

## Choose a maintained example

- [TripBot](https://github.com/TripSit/TripBot): TypeScript services, configuration validation, logging, Vitest, Prisma, and devcontainers.
- [Website](https://github.com/TripSit/website): Next.js, React, frontend tests, and application containers.
- [Reflect iOS](https://github.com/TripSit/reflect-ios): native Apple applications.
- [Infrastructure documentation](https://docs.tripsit.me): infrastructure concepts and service documentation. Check operational commands against the current private infrastructure configuration before using them.

Read the chosen repository's README, CONTRIBUTING.md, AGENTS.md, and release policy where present. Reuse the relevant patterns rather than copying an entire application.

## Patterns retained from the service template

- Make local setup reproducible. Document the required runtime and package manager, commit a lockfile, and provide a devcontainer or equivalent local setup when useful.
- Keep an example environment file containing names and safe placeholders. Validate required settings at startup and fail clearly when they are absent. Never log an entire environment/configuration object or include credentials in logs.
- Use consistent application logging with enough context to diagnose failures. Keep secrets and personal data out of log messages.
- Keep application code, editable configuration, and persistent runtime data separate. Do not commit runtime state or database dumps.
- Document how to run, lint, type-check, test, build, and stop the service. Shut down gracefully on termination.
- Use the maintained project's current workflow and deployment policy. Run checks for pull requests, keep workflow permissions narrow, and keep staging and production credentials separate.
- Use .gitignore and .dockerignore deliberately so credentials, local state, and generated output stay out of source control and build contexts.

The old template's example secrets, global environment logging, runtime pins, Node networking workaround, and old CodeQL/Drone/Sonar jobs should not be copied as defaults.

## Existing projects

Project-specific instructions remain authoritative. TripBot and the website use feature PRs into `uat`; production promotion follows each repository's release policy. This guide does not change either release process.

Historical source remains available in [TripSit/template](https://github.com/TripSit/template), including its license and Git history. No source files were removed as part of retirement.
