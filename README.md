# n8n Auto-Build Pipeline

## Multi-Model Self-Correcting Build System for Replit

A production-grade n8n automation system that converts natural language feature requests into implemented, tested code through an AI-driven pipeline with automatic error correction.

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Components](#components)
4. [Installation](#installation)
5. [Configuration](#configuration)
6. [Usage](#usage)
7. [Node Reference](#node-reference)
8. [Patch Loop System](#patch-loop-system)
9. [Reference File Regeneration](#reference-file-regeneration)
10. [Extending the System](#extending-the-system)
11. [Troubleshooting](#troubleshooting)

---

## Overview

This system automates the software development lifecycle:

```
Feature Request → FeatureSpec → MegaPrompt → Replit Build → Guards → Patch Loop → Merge → Docs
```

### Key Features

- **Natural Language Input**: Accept feature requests in plain English
- **Structured Specification**: Convert to validated FeatureSpec JSON
- **Constraint-Aware Prompts**: Generate MegaPromptV3 with file restrictions
- **Automated Building**: Execute via Replit Agent API
- **Guard Suite**: Lint, typecheck, tests, security, naming validation
- **Self-Correcting**: Critic agents diagnose and patch failures
- **Reference Regeneration**: Auto-update documentation after successful builds

---

## Architecture

```
┌─────────────────────────────────────────────────────────────────────────┐
│                           MASTER_PIPELINE                                │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                          │
│  ┌──────────┐   ┌──────────┐   ┌──────────┐   ┌──────────────────────┐  │
│  │  Manual  │──▶│  Reset   │──▶│   Auth   │──▶│  Generate            │  │
│  │  Start   │   │  + Seed  │   │  Smoke   │   │  FeatureSpec (LLM)   │  │
│  └──────────┘   └──────────┘   └──────────┘   └──────────────────────┘  │
│                                     │                    │               │
│                                     ▼                    ▼               │
│                              ┌──────────┐        ┌──────────────┐       │
│                              │  Auth    │        │   Validate   │       │
│                              │  Failed  │        │  FeatureSpec │       │
│                              │  ABORT   │        └──────────────┘       │
│                              └──────────┘               │               │
│                                                         ▼               │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                    BUILD PHASE                                    │   │
│  │  ┌──────────────┐   ┌──────────────┐   ┌──────────────────────┐  │   │
│  │  │  Generate    │──▶│  Send to     │──▶│  Capture Response    │  │   │
│  │  │  MegaPrompt  │   │  Replit      │   │  + Diff              │  │   │
│  │  └──────────────┘   └──────────────┘   └──────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                                                         │               │
│                                                         ▼               │
│  ┌──────────────────────────────────────────────────────────────────┐   │
│  │                    GUARD PHASE                                    │   │
│  │  ┌──────────────────────────────────────────────────────────────┐│   │
│  │  │  Guard Suite: Lint → TypeCheck → Tests → Auth → Security    ││   │
│  │  └──────────────────────────────────────────────────────────────┘│   │
│  └──────────────────────────────────────────────────────────────────┘   │
│                           │                                             │
│              ┌────────────┴────────────┐                                │
│              ▼                         ▼                                │
│       ┌──────────┐              ┌──────────┐                           │
│       │  Guards  │              │  Guards  │                           │
│       │  PASSED  │              │  FAILED  │                           │
│       └──────────┘              └──────────┘                           │
│              │                         │                                │
│              │                         ▼                                │
│              │    ┌─────────────────────────────────────────────┐      │
│              │    │              PATCH LOOP                      │      │
│              │    │  ┌─────────┐   ┌─────────┐   ┌─────────┐   │      │
│              │    │  │ Critic  │──▶│  Apply  │──▶│ Re-run  │   │      │
│              │    │  │ Agent   │   │  Patch  │   │ Guards  │───┼──┐   │
│              │    │  └─────────┘   └─────────┘   └─────────┘   │  │   │
│              │    │       ▲                            │        │  │   │
│              │    │       └────────────────────────────┘        │  │   │
│              │    │                (loop until pass or cap)     │  │   │
│              │    └─────────────────────────────────────────────┘  │   │
│              │                         │                           │   │
│              │                         ▼                           │   │
│              │                  ┌──────────┐                       │   │
│              │                  │Max Loops │                       │   │
│              │                  │ ABORT    │                       │   │
│              │                  └──────────┘                       │   │
│              ▼                                                     │   │
│  ┌──────────────────────────────────────────────────────────────┐ │   │
│  │                    COMPLETION PHASE                           │ │   │
│  │  ┌──────────┐   ┌──────────────┐   ┌──────────────────────┐  │ │   │
│  │  │  Merge   │──▶│  Regenerate  │──▶│    Final Summary     │  │ │   │
│  │  │  to Main │   │  References  │   │                      │  │ │   │
│  │  └──────────┘   └──────────────┘   └──────────────────────┘  │ │   │
│  └──────────────────────────────────────────────────────────────┘ │   │
│                                                                    │   │
└────────────────────────────────────────────────────────────────────┘   │
```

---

## Components

### 1. Workflow Files

| File | Purpose |
|------|---------|
| `workflows/MASTER_PIPELINE.json` | Main n8n workflow - import this into n8n |

### 2. Reference Files

| File | Purpose |
|------|---------|
| `reference-files/file_tree.json` | Project directory structure |
| `reference-files/file_relationships.json` | Module dependencies and relationships |
| `reference-files/naming_standards.json` | Naming conventions for all code elements |
| `reference-files/architecture_manifest.yaml` | Architecture rules and constraints |
| `reference-files/app_overview.md` | Human-readable project documentation |
| `reference-files/dependency_env.json` | Dependencies and environment config |
| `reference-files/pitfalls_and_bugs.md` | Known issues and resolutions |
| `reference-files/test_seed_config.json` | Test user accounts (CRITICAL) |

### 3. JSON Schemas

| File | Purpose |
|------|---------|
| `schemas/feature_spec.schema.json` | Validates FeatureSpec structure |
| `schemas/build_state.schema.json` | Validates pipeline state |
| `schemas/megaprompt.schema.json` | Validates MegaPrompt structure |

### 4. Templates

| File | Purpose |
|------|---------|
| `templates/MegaPromptV3.template.md` | Template for generating MegaPrompts |

---

## Installation

### Prerequisites

- n8n instance (self-hosted or cloud)
- OpenAI API key (or compatible LLM API)
- Replit account with Agent API access
- PostgreSQL database for the target project

### Step 1: Import Workflow

1. Open your n8n instance
2. Go to **Workflows** → **Import from File**
3. Select `workflows/MASTER_PIPELINE.json`
4. Click **Import**

### Step 2: Configure Credentials

Create the following credentials in n8n:

#### OpenAI API
- Type: `OpenAI API`
- API Key: Your OpenAI API key

#### Replit API (HTTP Header Auth)
- Type: `Header Auth`
- Name: `Authorization`
- Value: `Bearer YOUR_REPLIT_API_KEY`

### Step 3: Set Environment Variables

In your n8n environment, set:

```bash
# LLM Configuration
LLM_API_URL=https://api.openai.com/v1/chat/completions
LLM_MODEL=gpt-4-turbo-preview
CRITIC_MODEL=gpt-4-turbo-preview

# Replit Configuration
REPLIT_AGENT_API_URL=https://api.replit.com/v1/agent/execute
REPLIT_API_URL=https://api.replit.com/v1/git/merge
REPLIT_PROJECT_ID=your-project-id

# Application Configuration
APP_BASE_URL=http://localhost:3000

# Test Configuration
TEST_USER_EMAIL=test-admin@example.com
TEST_USER_PASSWORD=TestAdminPass123!

# Optional
NAMING_STANDARDS={"components":"PascalCase","functions":"camelCase"}
```

### Step 4: Deploy Reference Files

Copy the reference files to your project repository:

```bash
cp -r reference-files/ /path/to/your/project/automation/reference-files/
cp -r schemas/ /path/to/your/project/automation/schemas/
cp reference-files/test_seed_config.json /path/to/your/project/automation/testing/
```

---

## Configuration

### Patch Loop Settings

In the workflow, locate the "Initialize Pipeline State" node and adjust:

```javascript
const pipelineState = {
  // ...
  maxPatchLoops: 5,  // Maximum patch iterations before abort
  // ...
};
```

### Guard Suite Customization

Modify the "Guard Suite" node's bash script to add/remove checks:

```bash
# Add custom guards
if npm run custom-check 2>/dev/null; then
  CUSTOM_STATUS='passed'
else
  CUSTOM_STATUS='failed'
fi
```

### LLM Temperature

Adjust in HTTP Request nodes:

- FeatureSpec generation: `temperature: 0.2` (more deterministic)
- MegaPrompt generation: `temperature: 0.3` (slightly creative)
- Critic analysis: `temperature: 0.2` (precise diagnostics)

---

## Usage

### Basic Execution

1. Open the MASTER_PIPELINE workflow in n8n
2. Click **Execute Workflow**
3. In the Manual Start node, provide input:

```json
{
  "featureRequest": "Add a user profile page that displays the user's name, email, and profile picture. Include an edit button that opens a modal for updating the profile."
}
```

4. Monitor execution through the n8n canvas
5. Check final summary for results

### Triggering via Webhook

To enable webhook triggers:

1. Replace the Manual Start node with a Webhook node
2. Configure the webhook path (e.g., `/build-pipeline`)
3. Send POST requests:

```bash
curl -X POST https://your-n8n.com/webhook/build-pipeline \
  -H "Content-Type: application/json" \
  -d '{"featureRequest": "Your feature description here"}'
```

### Monitoring

- **Success Path**: Green nodes indicate completion
- **Failure Path**: Red nodes indicate abort
- **Patch Loop**: Watch iteration count in build state

---

## Node Reference

### Initialize Pipeline State
**Type**: Code  
**Purpose**: Creates initial build state object with configuration

**Key Settings**:
- `maxPatchLoops`: Cap on correction iterations
- `featureRequest`: Input from trigger

### Reset + Seed Database
**Type**: Execute Command  
**Purpose**: Resets test database and seeds test users

**Dependencies**: 
- `test_seed_config.json` must exist
- Database connection configured

### Auth Smoke Test
**Type**: HTTP Request  
**Purpose**: Validates auth system works before building

**Success**: 200 response with token  
**Failure**: Triggers abort path

### Generate FeatureSpec (LLM)
**Type**: HTTP Request  
**Purpose**: Converts natural language to structured spec

**Input**: Feature request string  
**Output**: FeatureSpec JSON

### Validate FeatureSpec
**Type**: Code  
**Purpose**: Validates FeatureSpec against schema, adds forbidden files

**Critical**: Ensures protected files list is complete

### Generate MegaPromptV3 (LLM)
**Type**: HTTP Request  
**Purpose**: Creates detailed build instructions for Replit

**Input**: FeatureSpec + naming standards  
**Output**: MegaPromptV3 markdown

### Send to Replit Agent
**Type**: HTTP Request  
**Purpose**: Executes build via Replit Agent API

**Settings**:
- `waitForCompletion: true`
- `autoCommit: false`
- `timeout: 300000` (5 minutes)

### Guard Suite
**Type**: Execute Command  
**Purpose**: Runs all validation checks

**Checks**:
1. Lint (`npm run lint`)
2. TypeCheck (`npx tsc --noEmit`)
3. Tests (`npm test`)
4. Security (`npm audit`)

### Critic Agent (LLM)
**Type**: HTTP Request  
**Purpose**: Analyzes failures and generates PatchSpec

**Input**: Failed guard results + FeatureSpec  
**Output**: PatchSpec with targeted fixes

### Apply Patch via Replit
**Type**: HTTP Request  
**Purpose**: Applies critic's patches to codebase

### Merge to Main
**Type**: HTTP Request  
**Purpose**: Merges feature branch to main after success

### Regenerate Reference Files
**Type**: Code  
**Purpose**: Updates project documentation

---

## Patch Loop System

### How It Works

1. Guards fail → enters patch loop
2. Loop count checked against `maxPatchLoops`
3. Critic Agent analyzes failures
4. PatchSpec generated with:
   - Diagnosis (root cause)
   - Target files
   - Specific fixes
   - Severity rating
5. Patch applied via Replit
6. Guards re-run
7. Loop continues or exits

### Loop Controls

```javascript
// In Update Loop State node
buildState.patchLoopCount += 1;  // Increment counter

// In Under Loop Cap? node
$json.patchLoopCount < $json.maxPatchLoops  // Check condition
```

### Breaking the Loop

Loop exits when:
- All guards pass → proceed to merge
- `patchLoopCount >= maxPatchLoops` → abort with failure

### PatchSpec Structure

```json
{
  "patchId": "patch-001",
  "severity": "high",
  "diagnosis": "TypeScript error: missing type annotation",
  "targetFiles": ["src/hooks/useProfile.ts"],
  "fixes": [
    {
      "file": "src/hooks/useProfile.ts",
      "action": "modify",
      "description": "Add User type to return value",
      "codeSnippet": "function useProfile(): User | null {"
    }
  ],
  "testFixes": [],
  "estimatedImpact": "Resolves TSC error, enables strict mode"
}
```

---

## Reference File Regeneration

### When It Happens

After successful merge to main, the pipeline regenerates:

1. `file_tree.json` - Updated with new files
2. `file_relationships.json` - Updated module dependencies
3. `pitfalls_and_bugs.md` - Appended with issues found (if any patches)

### Regeneration Logic

```javascript
// In Regenerate Reference Files node
const fileTree = {
  generatedAt: new Date().toISOString(),
  lastModifiedFiles: buildState.replitResponse?.modifiedFiles || []
};

// Pitfalls only updated if patches were needed
const pitfallsUpdate = buildState.patches.length > 0 ? {
  featureId: buildState.featureSpec.featureId,
  issues: buildState.critiques.map(c => c.patchSpec?.diagnosis),
  resolutions: buildState.patches.map(p => p.patchSpec?.fixes)
} : null;
```

### Manual Regeneration

To force regeneration outside the pipeline:

1. Create a minimal workflow with just the regeneration nodes
2. Execute after major refactors
3. Commit updated reference files

---

## Extending the System

### Adding New Guards

1. Edit the Guard Suite bash script:

```bash
# Add after existing checks
echo '{"name": "mycheck", "status": "running"}'
if npm run my-custom-check 2>/dev/null; then
  MY_STATUS='passed'
else
  MY_STATUS='failed'
fi
echo '{"name": "mycheck", "status": "'$MY_STATUS'"},'
```

2. Update Parse Guard Results to handle new check

### Adding New Critic Models

To use multiple critic perspectives:

1. Duplicate "Critic Agent (LLM)" node
2. Use different model or prompt
3. Merge outputs with majority voting

### Custom Reference Files

1. Create schema in `schemas/`
2. Create template in `reference-files/`
3. Add regeneration logic in "Regenerate Reference Files" node

### Webhook Integrations

Add notification nodes after key stages:

```javascript
// After Final Summary
// Add Slack/Discord/Email node
{
  "text": `Build ${summary.status}: ${summary.featureTitle}`,
  "fields": [
    { "title": "Feature ID", "value": summary.featureId },
    { "title": "Patches", "value": summary.metrics.totalPatchIterations }
  ]
}
```

---

## Troubleshooting

### Common Issues

#### Auth Smoke Test Fails
**Cause**: Test users not seeded or credentials wrong  
**Fix**: 
1. Verify `test_seed_config.json` exists
2. Check `TEST_USER_PASSWORD` env var
3. Run `npm run db:seed:test` manually

#### FeatureSpec Validation Fails
**Cause**: LLM output malformed  
**Fix**:
1. Check LLM response in node output
2. Adjust system prompt for stricter JSON
3. Lower temperature to 0.1

#### Replit Timeout
**Cause**: Build taking too long  
**Fix**:
1. Increase timeout in HTTP Request node
2. Break feature into smaller specs
3. Check Replit project status

#### Patch Loop Exhausted
**Cause**: Issue too complex for auto-fix  
**Fix**:
1. Review critic diagnostics
2. Check for architectural issues
3. Simplify feature request
4. Increase `maxPatchLoops` (carefully)

#### Guards Fail After Patch
**Cause**: Patch introduced new issues  
**Fix**:
1. Review patch spec for conflicts
2. Check forbidden files weren't touched
3. Verify critic has full context

### Debug Mode

Enable verbose logging:

1. Add Code node after each major step
2. Log full state:

```javascript
console.log(JSON.stringify($json, null, 2));
return $input.all();
```

### Recovery

If pipeline fails mid-execution:

1. Check last successful node
2. Extract build state from that node's output
3. Create manual workflow to resume from that point
4. Or reset and re-run with simpler request

---

## File Manifest

```
n8n-pipeline/
├── workflows/
│   └── MASTER_PIPELINE.json          # Main n8n workflow
├── reference-files/
│   ├── file_tree.json                # Project structure
│   ├── file_relationships.json       # Module dependencies
│   ├── naming_standards.json         # Naming conventions
│   ├── architecture_manifest.yaml    # Architecture rules
│   ├── app_overview.md              # Project documentation
│   ├── dependency_env.json          # Dependencies & env vars
│   ├── pitfalls_and_bugs.md         # Known issues
│   └── test_seed_config.json        # Test accounts (CRITICAL)
├── schemas/
│   ├── feature_spec.schema.json     # FeatureSpec validation
│   ├── build_state.schema.json      # Pipeline state validation
│   └── megaprompt.schema.json       # MegaPrompt validation
├── templates/
│   └── MegaPromptV3.template.md     # MegaPrompt template
└── README.md                         # This file
```

---

## License

MIT License - See LICENSE file for details.

---

## Support

For issues or questions:
1. Check Troubleshooting section above
2. Review n8n execution logs
3. Verify all credentials and env vars
4. Test individual nodes in isolation

---

*Generated by n8n Auto-Build Pipeline System v1.0.0*
