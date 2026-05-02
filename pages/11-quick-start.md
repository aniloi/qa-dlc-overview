# Quick Start

Up and running in 3 steps

<div class="grid grid-cols-2 gap-8 mt-4">

<div>

<v-click>

### 1. Download & Extract

```bash
# From GitHub Releases
unzip qa-dlc-workflows-v1.0.0.zip
```

</v-click>

<v-click>

### 2. Install for your agent

```bash
# Kiro
mkdir -p .kiro/steering
cp -R qa-dlc-rules/qa-dlc-core .kiro/steering/
cp -R qa-dlc-rules/qa-dlc-rule-details .kiro/

# Claude Code / Copilot / Cursor / Cline
cp qa-dlc-rules/qa-dlc-core/core-workflow.md QA-CLAUDE.md
cp -r qa-dlc-rules/qa-dlc-rule-details/ .qa-dlc-rule-details/
```

</v-click>

</div>

<div>

<v-click>

### 3. Trigger the workflow

```bash
Using QA-DLC, write feature files for CLM-123
```

</v-click>

<v-click>

<div class="mt-4 space-y-1 text-sm">

**The AI will automatically:**

- Detect your framework layout
- Read your user stories
- Extract your Gherkin conventions
- Inventory existing step definitions
- Produce `gherkin_plan.md` for review
- Wait for your approval
- Write each `.feature` file one at a time

</div>

</v-click>

</div>

</div>

<!--
The workflow is pretty easy to get started with. 
1. Download and extract the workflows zip file from GitHub
2. Copy and paste the commands to install the appropriate files for your agent
3. Trigger the workflow in MCP or Folder mode
-->
