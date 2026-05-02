---
zoom: 0.85
---

# AI-Assisted Setup

Skip the manual steps — let your agent do it

<div class="grid grid-cols-2 gap-8 mt-3">

<div v-click>

### Paste this into your agent

```text
Set up QA-DLC in this project by doing the following:

1. Download the latest QA-DLC release:
   - Use the GitHub API to find the latest release asset URL:
     curl -sL https://api.github.com/repos/aniloi/qa-dlc-workflows/releases/latest \
       | grep -o '"browser_download_url": *"[^"]*"' \
       | head -1 | cut -d'"' -f4
   - Download the zip to /tmp/qa-dlc-rules.zip
   - Extract: unzip -o /tmp/qa-dlc-rules.zip -d /tmp/qa-dlc-release
   - Copy qa-dlc-rules/ into .qa-dlc at the project root
   - Clean up: rm -rf /tmp/qa-dlc-rules.zip /tmp/qa-dlc-release

2. Create the appropriate rules/steering file for your IDE.

3. File content: When the user invokes QA-DLC, read and follow
   `.qa-dlc/qa-dlc-rules/qa-dlc-core/core-workflow.md`

4. Add `.qa-dlc` to `.gitignore`.

5. Confirm what file you created and that `.qa-dlc` is gitignored.
```

</div>

<div class="flex flex-col gap-3 justify-start">

<div v-click class="p-2 bg-[#E5E9F6] rounded text-xs leading-tight opacity-80 mt-10">

**Requires shell access** — validated with Kiro, Claude Code, and Cursor.
Agents without shell access (e.g. Copilot Chat) should use the manual Quick Start.

</div>

<div v-click class="space-y-1 text-sm">

**The agent will automatically:**

- Fetch the latest release from GitHub
- Extract and place rule files at `.qa-dlc/`
- Create the correct instruction file for your IDE
- Add `.qa-dlc` to `.gitignore`
- Confirm setup is complete

</div>

<div v-click class="p-3 bg-[#FFF8E1] rounded text-sm text-[#b45309]">
  ⚠️ Experimental — verify the created files before triggering the workflow
</div>

</div>

</div>

<!--
This is an experimental alternative to the manual quick start. Instead of running the copy commands yourself, you paste a single setup prompt into your agent and it handles everything: downloading the release, placing the files, creating the right instruction file for your IDE, and gitignoring the directory.

It's been validated with Kiro, Claude Code, and Cursor — any agent with shell access should work. Agents without shell access like Copilot Chat in the browser should stick to the manual approach.

Since it's experimental, worth a quick sanity check on the created files before you kick off your first workflow.
-->
