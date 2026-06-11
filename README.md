# E2E Agentic AI QA Workflow

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Playwright](https://img.shields.io/badge/Playwright-1.60+-green.svg)](https://playwright.dev)
[![GitHub Copilot](https://img.shields.io/badge/GitHub%20Copilot-Agents-blue.svg)](https://docs.github.com/copilot)

A framework of GitHub Copilot custom agents that automate the entire QA lifecycle — from a plain-English user story to passing Playwright tests and a release-ready test report — with zero manual test authoring.

---

## What Is This?

You write a **user story**. The agents do the rest:

```
User Story → Requirements → Test Plan → Test Code → Execution → Healing → Report
```

Each step is handled by a specialized Copilot agent that collaborates through a declarative workflow definition. The agents use a real browser (via Playwright MCP) to explore your app, generate tests, run them, auto-fix failures, and produce a comprehensive report.

**This is NOT a test framework.** It is a set of agent definitions and a workflow orchestrator that turns GitHub Copilot into an autonomous QA team.

---

## How the Workflow Works

```mermaid
flowchart LR
    A[User Story] --> B[Requirements Analysis]
    B --> C[Auth Setup<br/>if needed]
    C --> D[Test Planning<br/>explores app via browser]
    D --> E[Test Generation<br/>Playwright code]
    E --> F[Test Execution<br/>& Auto-Healing]
    F --> G[Report Generation]
```

| Station | Agent | What It Does |
|---------|-------|-------------|
| 1. Requirements | `@requirements-analyzer` | Extracts testable acceptance criteria, identifies auth needs |
| 2. Auth Setup | `@auth-setup` | Interactive login, saves browser session for reuse (skipped if no auth) |
| 3. Test Planning | `@playwright-test-planner` | Opens your app in a real browser, captures DOM model, writes test plan |
| 4. Test Generation | `@playwright-test-generator` | Produces `.spec.ts` files from the plan using captured locators |
| 5. Execution & Healing | `@playwright-test-healer` | Runs tests, diagnoses failures, rewrites broken selectors/assertions |
| 6. Reporting | `@test-report-generator` | Aggregates results into a release-recommendation report |

The **`@qa-orchestrator`** agent drives the whole pipeline. You can also run any agent individually.

---

## Prerequisites

| Requirement | Why |
|-------------|-----|
| **VS Code** | Copilot agents run inside VS Code Chat |
| **GitHub Copilot** (with agent mode) | Powers all AI agents |
| **Node.js ≥ 18** | Runs Playwright |
| **Playwright MCP server** | Gives agents a real browser to explore your app |

---

## Setup

```bash
# 1. Clone this repo
git clone https://github.com/<your-org>/e2e-agentic-qa-workflow.git
cd e2e-agentic-qa-workflow

# 2. Install dependencies
npm install

# 3. Install Playwright browsers
npx playwright install --with-deps
```

### Configure the Playwright MCP Server

The agents need the **Playwright MCP** browser tool to explore your application. Add it to your VS Code MCP config (`.vscode/mcp.json` is included as a template):

```jsonc
{
  "servers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

> Verify it works: open Copilot Chat → type `#playwright` → you should see the MCP tool listed.

---

## Usage Guide

### Step 1: Write a User Story

Create a markdown file in `user-stories/`. Use the template:

```markdown
# User Story: Login Flow

## Application Under Test
**App name**: my-app
**App URL**: https://my-app.example.com/login

## Description
As a registered user, I want to log in so that I can access my dashboard.

## Acceptance Criteria

### AC1: Successful login
**Given** I am on the login page
**When** I enter valid credentials and click Sign In
**Then** I am redirected to the dashboard

### AC2: Invalid password
**Given** I am on the login page
**When** I enter an incorrect password
**Then** I see an error message "Invalid credentials"
```

A template is available at `user-stories/_template.md`.

### Step 2: Run the Workflow

Open **Copilot Chat** in VS Code and type:

```
@qa-orchestrator Execute QA workflow

User story: user-stories/login.md
App URL: https://my-app.example.com/login
App name: my-app
```

The orchestrator will work through each station, showing progress in chat.

### Step 3: Review Output

All output lands in `specs/<app-name>/`:

```
specs/my-app/
├── requirements.md       # Structured requirements
├── test-plan.md          # AI-generated test scenarios
├── dom-model.json        # Captured page structure
├── tests/
│   ├── playwright.config.ts
│   ├── auth.setup.ts     # (if auth was needed)
│   └── login.spec.ts     # Generated Playwright tests
├── results/
│   ├── results.json      # Pass/fail data
│   └── healing-log.md    # What the healer fixed
└── reports/
    └── test-report.md    # Final QA report
```

---

## Running Agents Individually

You don't have to run the full pipeline. Each agent works standalone:

```
# Just extract requirements
@requirements-analyzer Analyze user-stories/login.md

# Just create a test plan (opens real browser)
@playwright-test-planner Create test plan for my-app at https://my-app.example.com

# Just generate test code from an existing plan
@playwright-test-generator Generate tests from specs/my-app/test-plan.md

# Just run and heal existing tests
@playwright-test-healer Run and fix tests in specs/my-app/tests/

# Just generate a report from existing results
@test-report-generator Create report for my-app
```

---

## Regression Testing (Re-running Existing Tests)

Once tests are generated, reuse them without regenerating:

```
@qa-orchestrator Run regression tests for my-app
```

This skips requirements/planning/generation and goes straight to execution → healing → reporting.

### When to regenerate vs reuse

| Regenerate (full workflow) | Reuse (regression) |
|---|---|
| New feature added | Daily/weekly validation |
| Requirements changed | Pre-release check |
| Major UI redesign | Bug fix verification |

---

## Authentication

If your app requires login, the workflow handles it automatically:

1. `@requirements-analyzer` detects auth requirements from your user story
2. `@auth-setup` agent prompts you for credentials (via environment variables)
3. It performs interactive login (pauses for MFA if needed)
4. Saves the browser session — all subsequent agents reuse it

**Set credentials as environment variables:**
```bash
export APP_USERNAME="your-test-user"
export APP_PASSWORD="your-test-password"
```

---

## Project Structure

```
e2e-agentic-qa-workflow/
├── .github/
│   ├── agents/           ← Agent definitions (the core of this project)
│   │   ├── qa-orchestrator.agent.md
│   │   ├── requirements-analyzer.agent.md
│   │   ├── playwright-test-planner.agent.md
│   │   ├── playwright-test-generator.agent.md
│   │   ├── playwright-test-healer.agent.md
│   │   ├── auth-setup.agent.md
│   │   └── test-report-generator.agent.md
│   └── workflows/
│       └── qa-workflow.yml    ← Declarative workflow definition
├── .vscode/
│   └── mcp.json               ← MCP server config template
├── user-stories/              ← YOUR INPUT: write user stories here
│   └── _template.md
├── specs/                     ← GENERATED OUTPUT (git-ignored)
├── package.json
└── README.md
```

**What you commit:** agents, workflow, user stories, config.  
**What you don't commit:** specs/, test-results/, screenshots, auth sessions, DOM snapshots.

---

## Customization

### Modify Agent Behavior

Each agent is defined in `.github/agents/<name>.agent.md`. You can:
- Change the agent's instructions and persona
- Add/remove MCP tools it can access
- Adjust quality gates in the workflow

### Modify the Workflow

Edit `.github/workflows/qa-workflow.yml` to:
- Add/remove stations
- Change gate criteria
- Adjust input/output paths
- Add new agents to the pipeline

### Add MCP Servers

Add tools to `.vscode/mcp.json` for agents to use (e.g., GitHub MCP for git operations, custom API tools).

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| Agent not found | Verify `.github/agents/` files exist. Reload VS Code window. |
| "Playwright MCP not connected" | Check `.vscode/mcp.json`. Run `npx @playwright/mcp@latest` to test. |
| Tests fail repeatedly after healing | App may have changed significantly — regenerate with full workflow. |
| Auth not working | Ensure `APP_USERNAME`/`APP_PASSWORD` env vars are set. Check MFA prompts. |

---

## Roadmap

- [ ] Visual regression testing (screenshot diff)
- [ ] API test generation
- [ ] Accessibility test automation
- [ ] Cross-browser test generation
- [ ] CI/CD integration examples
- [ ] Test prioritization based on code changes

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Security

See [SECURITY.md](SECURITY.md) for security considerations around credentials and auth sessions.

## License

MIT — see [LICENSE](LICENSE).

---

**Questions?** [Open an issue](https://github.com/manishpandey0626/e2e-agentic-qa-workflow/issues) or ask `@qa-orchestrator` in Copilot Chat.
