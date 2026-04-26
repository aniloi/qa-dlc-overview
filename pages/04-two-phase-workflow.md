# Two-Phase Workflow

<div class="flex flex-col items-center gap-3 mt-4">

<div class="w-full border border-[#2452F2] rounded-lg px-4 pt-3 pb-1 bg-[#E5E9F6]">
<div class="text-[#2452F2] font-bold text-sm mb-1">🔍 Phase 1: Discovery</div>

```mermaid {scale: 0.65}
flowchart LR
  A[Workspace Detection] --> B[Story Analysis] --> C[Convention Extraction] --> D[Step Inventory] --> E[Gherkin Plan]
  style E fill:#2452F2,stroke:#1a3db8,color:#fff
```

</div>

<div class="text-[#7AC843] font-bold text-sm tracking-wide">✅ You approve ↓</div>

<div class="w-full border border-[#7AC843] rounded-lg px-4 pt-3 pb-1 bg-[#D5E5D7]">
<div class="text-[#7AC843] font-bold text-sm mb-1">✍️ Phase 2: Execution</div>

```mermaid {scale: 0.65}
flowchart LR
  G[Feature File Generation] --> H[Cross-Feature Consistency Check]
```

</div>

</div>

<div class="text-center mt-2 opacity-60 text-xs">The plan gate is the key — nothing is written without your explicit approval</div>

<!--
The two phases are: Discovery and Execution. The approval gate between phases is key here; it gives the human a chance to insert themselves back in the loop if and anything was misunderstood by the agent.

Lets look at each phase in detail...
-->
