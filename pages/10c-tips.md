---
transition: slide-left
---

# Tips for Best Results

Lessons learned from running QA-DLC on real tickets

<div class="grid grid-cols-2 gap-8 mt-6 text-sm">

<div class="space-y-4">

<v-clicks>

<div class="flex gap-3">
  <span class="text-[#2452F2] text-lg">🎯</span>
  <div><strong>Be specific in your trigger prompt</strong><br><span class="opacity-70">Include the Jira key or folder path. Vague prompts produce vague plans.</span></div>
</div>

<div class="flex gap-3">
  <span class="text-[#2452F2] text-lg">📄</span>
  <div><strong>Have a clean style reference file</strong><br><span class="opacity-70">Convention extraction learns from your best existing feature file — make sure it's one you're proud of.</span></div>
</div>

<div class="flex gap-3">
  <span class="text-[#2452F2] text-lg">🗂</span>
  <div><strong>Keep your step inventory tidy</strong><br><span class="opacity-70">Inconsistent existing steps get learned as conventions. Clean up before you run.</span></div>
</div>

</v-clicks>

</div>

<div class="space-y-4">

<v-clicks>

<div class="flex gap-3">
  <span class="text-[#7AC843] text-lg">🔍</span>
  <div><strong>Actually review the plan</strong><br><span class="opacity-70">The approval gate only works if you read it. Rubber-stamping defeats the whole point.</span></div>
</div>

<div class="flex gap-3">
  <span class="text-[#7AC843] text-lg">🔗</span>
  <div><strong>Use MCP when you can</strong><br><span class="opacity-70">Fetching directly from Jira gives the AI full acceptance criteria — not just what you remembered to paste.</span></div>
</div>

<div class="flex gap-3">
  <span class="text-[#7AC843] text-lg">⚠️</span>
  <div><strong>Establish conventions first</strong><br><span class="opacity-70">If your team has no existing Gherkin style, define it before running. The workflow amplifies what's already there.</span></div>
</div>

</v-clicks>

</div>

</div>

<!--
Practical tips from real usage:
- Make sure the story has well defined ACs and describes the problem statement well; rarer than you think
- Use a naming convention that a junior intern can understand, not one that is convenient for you and useful to other domain expert only
- Create a STEP-INVENTORY.md file, that cuts through the noise and finds the high leverage and preferred step definitions for your test scenarios
- self-explanatory
- Because the MCP also scans child/linked tickets, it is able to put together a full picture of what a test plan for this must cover
- Create a FEATURES-README.md file to map feature files, their intent, and keywords to help agents identify which feature files contain relevant scenarios

The key theme: QA-DLC amplifies what's already there — good inputs produce great outputs.
-->
