---
transition: fade-out
---

# The Problem

Writing BDD tests with AI today is ad-hoc

<div class="grid grid-cols-2 gap-8 mt-4">

<v-clicks>

- "Just write some tests for this story" → inconsistent output
- AI invents new step definitions instead of reusing existing ones
- No plan review — feature files appear before you can catch mistakes
- Declarative intent gets lost in UI click-through procedures
- Sessions interrupted mid-way leave orphaned, inconsistent files

</v-clicks>

<div v-click class="p-5 border border-red-400 rounded-lg bg-red-50">
  <div class="text-red-600 font-bold mb-2">❌ Without QA-DLC</div>
  <div class="text-sm opacity-80">
    "Write Gherkin tests for CLM-123"<br><br>
    → AI immediately generates 8 feature files<br>
    → 40 new step definitions invented<br>
    → Naming inconsistent with your codebase<br>
    → No review, no plan, no audit trail
  </div>
</div>

</div>

<!--
AI coding assistants are powerful but undisciplined when it comes to BDD test authoring

Before AI-DLC, this is what writing BDD tests with AI was like: 
- inconsistent and unpredictable output from test to test
- no scanning of repo for what is already implemented; writes everything from scratch
- 0 to 100 with no breaks; makes assumptions about what you mean and delivers test cases before you have a chance to correct it if those assumptions turn out to be false
- without scanning existing cases, it might assume an imperative intent (i.e., When I click the "Login" button, And I type "user@example.com" into the email field, And I type "password123" into the password field, And I click "Submit"), when we actually wanted declarative, behavior-driven steps (i.e., When I log in as a registered user). The latter keeps tests resilient to API changes and focused on what the system does rather than how a user mechanically operates it.
- no way to pick up from where you left off without keeping terminal or chat session open

Without QA-DLC, you will get a bunch of new files and code that does nothing to move the needle forward, and if anything, should you blindly accept what it offers, will actually take you way off the path, which you then need to spend even more time to course-correct to.
-->
