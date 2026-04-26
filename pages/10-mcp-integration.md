# MCP Integration

Jira-native story input via Model Context Protocol

<div class="grid grid-cols-2 gap-8 mt-6">

<div>

### Without MCP

<v-clicks>

- Place story `.md` files in `aidlc-docs/inception/user-stories/`
- AI reads them from the filesystem
- Works with any agent, no extra config

</v-clicks>

</div>

<div>

### With MCP Atlassian

<v-clicks>

- Trigger with a Jira key: `CLM-123`, `PROJ-456`
- AI fetches issue content directly from Jira
- Acceptance criteria, description, and linked stories all pulled automatically
- Requires MCP Atlassian server configured in your assistant

</v-clicks>

</div>

</div>

<v-click>

```bash
# Jira mode — AI fetches the story via MCP
Using QA-DLC, write feature files for CLM-123

# Folder mode — AI reads from filesystem
Using QA-DLC, write feature files for the stories in aidlc-docs/inception/user-stories/
```

</v-click>

<!--
MCP integration is optional but does allow for test authoring outside of the AI-DLC workshop. Without it, folder mode works just as well. 

Folder mode is what was primarily used during AI-DLC workshops, where we told AI to read from the user-story directory to come up with a test plan. This will still work.

MCP mode will be useful day-to-day QA testing as AI-DLC workflow has not been adopted company-wide yet. It will fetch and extract the issue from Jira, along with with its AC, description and linked stories so that it has a full picture.

Here's an example of each mode in action.
-->
