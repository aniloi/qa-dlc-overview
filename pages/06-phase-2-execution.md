---
transition: fade-out
---

# Phase 2: Execution

Writing happens one file at a time, per the approved plan

<div class="grid grid-cols-2 gap-8 mt-8">

<div>

### Feature File Generation

<v-clicks>

- Writes <strong>one <code>.feature</code> file at a time</strong>
- Checks off each file in the plan as it goes
- Reuses existing step definitions — new steps are a last resort
- Enforces declarative Gherkin (behavior, not UI clicks)
- Logs every action to `aidlc-docs/audit.md`

</v-clicks>

</div>

<div>

### Cross-Feature Consistency Check

<v-clicks>

- Runs after all files are written
- Validates no duplicate scenario names
- Confirms consistent tagging across files
- Checks uniform abstraction level
- Flags any deviations for your review

</v-clicks>

</div>

</div>

<!--
Next is the Execution phase, which is disciplined and sequential. 
- one feature file at a time
- crosses off things in its todo list as it completes them for auditing
- the mature the repo, the less new step defs will be required
- keeps steps declarative
- keeps track of its own work as well as user requests

The consistency check at the end is a safety net.
- validates it created no duplicate scenarios and followed consistent tagging across feature files
- raises if there are any deviations from what you approved vs what it executed
-->
