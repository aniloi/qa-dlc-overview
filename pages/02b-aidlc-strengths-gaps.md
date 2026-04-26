---
transition: fade-out
---

# AI-DLC: Where It Shines & Where It Stops

The repo that inspired QA-DLC — built for devs, not QA integration testing

<div class="grid grid-cols-2 gap-8 mt-6">

<div class="p-5 border border-[#7AC843] rounded-lg">
  <div class="text-[#7AC843] font-bold mb-3">✅ What it does well for devs</div>
  <div class="text-sm space-y-2 opacity-85">
    <v-clicks>
      <div>📋 <strong>Plan-first, human-approved</strong> — AI never writes code until you sign off on the plan</div>
      <div>🔁 <strong>Works with any AI tool</strong> — Kiro, Claude Code, Cursor, Copilot, Cline, Amazon Q</div>
      <div>🧠 <strong>Learns your codebase</strong> — reverse-engineers existing code before making changes</div>
      <div>📝 <strong>Full audit trail</strong> — every decision and approval is logged automatically</div>
      <div>🔌 <strong>Extensible</strong> — opt-in rule packs for security, testing patterns, and more</div>
    </v-clicks>
  </div>
</div>

<div class="p-5 border border-red-400 rounded-lg">
  <div class="text-red-500 font-bold mb-3">❌ Where it falls short for QA</div>
  <div class="text-sm space-y-2 opacity-85">
    <v-clicks>
      <div>🚫 <strong>No Gherkin awareness</strong> — nothing prevents AI from inventing new step definitions instead of reusing yours</div>
      <div>📄 <strong>Test output is just docs</strong> — "Build and Test" produces markdown instructions, not runnable test files</div>
      <div>🔬 <strong>Only niche testing supported</strong> — the one testing add-on covers random-input edge cases, not "does Service A talk to Service B correctly?"</div>
      <div>⏰ <strong>QA has no seat at the planning table</strong> — testing only appears after all code is written</div>
      <div>🚧 <strong>Deployment & env validation: not built</strong> — the operations phase is explicitly marked as a placeholder</div>
    </v-clicks>
  </div>
</div>

</div>

<!--
Then came AI-DLC...
Here's some of what I liked about the AI-DLC workflow:
- The agent thinks about the task, makes a plan for what it needs to do to achieve it, then asks you (the owner) if you're okay with it before proceeding further
- The workflow is tool agnostic. In the workshop I used it with Kiro much like everyone else, but was also able to use it with OpenCode inside Intellij's integrated terminal shell with copilot authentication for Anthropic model usage
- It spends time learning your codebase and existing patterns so that it can follow established best practices as set by your and your team
- every change requested and actions taken is logged, you can pick up from a previous session without needing to provide something that was already covered
- didn't get to play around with extensions, but i'm a fan of anything modular and extensible via add-ons

As much as I liked what AI-DLC enabled for Product and Devs, I felt that it could be made more valuable for our QA team if it addressed these problems:
- writing gherkin steps from scratch based on the model's training, not our codebase
- test plan only, but nothing executable
- when testing its own code, it only did unit testing, with input and output validation. zero integration testing, which is QA's main task and value to company
- qa is there during planning for gesture only imo, but isn't able to contribute in any meaningful way until code is written
- the operations phase was not covered beyond a theoretical approach during workshop

In essence, AI-DLC is a solid dev workflow foundation, but QA integration testing needs its own discipline layered on top. That's what QA-DLC addresses.
-->
