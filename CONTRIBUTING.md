# Contributing

Thank you for your interest in contributing to the E2E Agentic QA Workflow!

## Getting Started

1. Fork this repository
2. Clone your fork locally
3. Install dependencies: `npm install`
4. Install Playwright browsers: `npx playwright install --with-deps`

## What to Contribute

- **New agent definitions** — Add agents in `.github/agents/`
- **Workflow improvements** — Enhance `.github/workflows/qa-workflow.yml`
- **Bug fixes** — Fix issues with agent behavior or workflow logic
- **Documentation** — Improve README, add examples, clarify usage
- **Example user stories** — Add well-structured user stories in `user-stories/`

## Guidelines

### Do

- Keep agent definitions focused on a single responsibility
- Test your changes against the smoke example (`user-stories/smoke.md`)
- Document new agents/features in the README
- Follow existing code style and naming conventions

### Don't

- Commit generated output (test results, reports, screenshots, `.auth/` sessions)
- Add credentials, API keys, or tokens
- Modify `package-lock.json` without a dependency change
- Add unnecessary dependencies

## Pull Request Process

1. Create a feature branch from `main`
2. Make your changes
3. Ensure the `.gitignore` excludes any generated output
4. Update documentation if adding new agents or features
5. Submit a PR with a clear description of what and why

## Reporting Issues

- Use GitHub Issues
- Include steps to reproduce
- Mention which agent/workflow station is affected
- Attach relevant logs (redact any sensitive URLs or credentials)

## Code of Conduct

Be respectful and constructive. We follow the [Contributor Covenant](https://www.contributor-covenant.org/version/2/1/code_of_conduct/).
