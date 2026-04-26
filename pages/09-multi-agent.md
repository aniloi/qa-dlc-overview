# Multi-Agent Support

Works with every major AI coding assistant

<div class="grid grid-cols-2 gap-8 mt-4">

<v-clicks>

- **Kiro** — `.kiro/steering/qa-dlc-core/` (steering files, auto-loaded)
- **Claude Code** — `QA-CLAUDE.md` at project root
- **GitHub Copilot** — `.github/qa-copilot-instructions.md`
- **Cursor** — `.cursor/rules/qa-dlc-workflow.mdc`
- **Cline** — `.clinerules/qa-dlc-workflow.md`
- **AGENTS.md** — `QA-AGENTS.md` generic fallback

</v-clicks>

<div>

<div v-click>

```bash
# Trigger the workflow in any assistant:

Using QA-DLC, write feature files for CLM-123

Using QA-DLC, write Gherkin scenarios
for the stories in aidlc-docs/inception/
user-stories/
```

</div>

<div v-click class="mt-4 p-3 bg-[#E5E9F6] rounded text-sm text-[#2452F2]">
  💡 All agents use the same <code>core-workflow.md</code> — one source of truth, multiple deployment targets
</div>

</div>

</div>

<!--
QA-DLC is agent-agnostic. The same workflow file works across all major AI coding assistants. list them.

Notice the file naming convention; each has a 'qa-' prefix, to avoid conflict with files of the same name written by the AI-DLC process, allowing for this workflow to be used solo as well as well with AI-DLC.

To activate the workflow, simply start your prompt with, "Using QA-DLC..."
-->
