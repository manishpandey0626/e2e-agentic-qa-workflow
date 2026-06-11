# Workflows Directory

## Overview

This directory contains the declarative workflow definition used by the `@qa-orchestrator` agent. All testing (E2E and regression) is done through agents, not GitHub Actions.

## Active Workflow

### `qa-workflow.yml` - Declarative QA Workflow
**Type**: Declarative workflow definition (NOT GitHub Actions)  
**Purpose**: Defines stations, agents, inputs, outputs, and gates for both E2E and regression testing  
**Execution**: Via `@qa-orchestrator` agent in VS Code Copilot Chat

**Stations**:
1. Requirements Analysis (`@requirements-analyzer`)
2. Test Planning (`@playwright-test-planner`)  
3. Exploratory Testing (manual/AI-assisted)
4. Test Generation (`@playwright-test-generator`)
5. Test Execution (`@playwright-test-healer`)
6. Test Reporting (`@test-report-generator`)
7. Git Commit (automated)

---

## Usage Modes

### Mode 1: Full E2E Test Generation

Generate new tests from user stories:

```
@qa-orchestrator Execute QA workflow

User story: user-stories/checkout.md
App URL: https://demo-store.com
App name: ecommerce
```

**Flow**: Stations 1-7 (all stations executed)

---

### Mode 2: Regression Testing

Run existing tests without generating new ones:

```
@qa-orchestrator Run regression tests for ecommerce
```

**Flow**: 
1. Discover tests in `tests/ecommerce/`
2. Execute with `@playwright-test-healer` (uses `test_run` MCP tool)
3. Generate report with `@test-report-generator`

**2-step workflow as requested**:
- Step 1: Execute existing test cases
- Step 2: Generate report

---

## How It Works

```
Agent-Based Testing (All workflows):
  @qa-orchestrator 
    ↓
  Reads qa-workflow.yml 
    ↓
  Invokes appropriate agents via runSubagent
    ↓
  Agents use MCP tools (test_run, generator_write_test, etc.)
    ↓
  Generates/runs tests + creates reports
```

**Key Points**:
- ✅ No GitHub Actions - all execution via agents
- ✅ No CLI commands - agents use MCP tools
- ✅ Both E2E and regression handled by same orchestrator
- ✅ Regression is simplified 2-step workflow (execute + report)
