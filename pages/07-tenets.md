# The 6 Tenets

The principles that govern every QA-DLC session

<div class="text-sm leading-snug mt-3">
<v-clicks>

1. **Plan first, write second** — no `.feature` file before `gherkin_plan.md` is approved
2. **Reuse over invention** — every new step definition is a last resort, not a first instinct
3. **Declarative always** — Gherkin describes what the system does, not how to operate the UI
4. **One file at a time** — feature files are written sequentially with a checkbox marked after each
5. **Complete audit trail** — every user input is captured verbatim in `aidlc-docs/audit.md`
6. **Ask when ambiguous, decide when clear** — flags genuine ambiguities; doesn't ask about things it can determine from conventions

</v-clicks>
</div>

<v-click>
<div class="mt-4 p-3 bg-[#E5E9F6] rounded text-sm text-[#2452F2]">
  💡 Without explicit rules, AI optimizes for speed over correctness. Tenets give it a consistent decision framework across every session, story, and team.
</div>
</v-click>

<!--
Every QA-DLC session follows these 6 basic tenets. These are the workflow's philosophical backbone. Each one addresses a specific failure mode of unconstrained AI test authoring.
- no approval, no feature files
- reuse existing stepdefs whenever possible
- write steps with declarative, not imperative intent
- one at a time, cross it off todo list as you go
- remember user feedback and actions so it need not be repeated for same user story
- answer question using jira and/or codebase before raising any ambiguities; move forward only when clear on expectations and outcome

The rules makes the workflow slower than non-AI-DLC flows, but that is because without any constraints the AI will value speed over correctness. And in our role, speed is worth sacrificing for correctness.
-->
