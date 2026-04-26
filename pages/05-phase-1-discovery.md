---
transition: slide-up
---

# Phase 1: Discovery

Five stages that run before a single line of Gherkin is written

<div class="mt-3 text-sm">

| Stage | What Happens |
|-------|-------------|
| **Workspace Detection** | Detects repo structure, step definitions location, and style reference feature file |
| **Story Analysis** | Reads every user story, extracts acceptance criteria, flags ambiguities |
| **Convention Extraction** | Learns your team's tagging, naming, and abstraction style from existing feature files |
| **Step Inventory** | Catalogs all existing step definitions grouped by domain |
| **Gherkin Plan** | Produces `gherkin_plan.md` with story→scenario mapping, reuse inventory, and open questions |

</div>

<v-click>
<div class="mt-3 p-2 border border-[#FFCC40] rounded bg-[#FFEFC2] text-sm text-[#3E434C]">
  ⚠️ <strong>The plan must be explicitly approved before anything is written.</strong> The AI will wait.
</div>
</v-click>

<!--
First is the discovery stage. The main message here is that the AI does a lot of reading and analysis before it ever writes.

- It detects the workspace and orients itself to the directory structure
- It analyzes the user story, acceptance criteria and raises any ambiguities
- It learns the style from existing feature files, including naming and tagging conventions
- it creates a catalogue of all existing step definitions by domain
- It creates a plan, with test cases mapped to functionalities being tested

The agent will wait, as per its instructions, at the approval gate, before allowed to continue with user's explicit approval of its plan.
-->
