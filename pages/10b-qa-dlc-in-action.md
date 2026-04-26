---
transition: slide-left
---

# QA-DLC in Action

Real tickets tested using the QA-DLC workflow

<div class="grid grid-cols-3 gap-6 mt-8">

<div class="p-4 border border-[#2452F2] rounded-lg flex flex-col gap-2">
  <div class="flex items-center justify-between">
    <span class="text-xs font-bold px-2 py-0.5 rounded bg-[#E5E9F6] text-[#2452F2]">Story</span>
    <span class="text-xs font-bold px-2 py-0.5 rounded bg-green-100 text-green-700">Done</span>
  </div>
  <a href="https://drivewealth.atlassian.net/browse/CLM-4801" target="_blank" class="text-[#2452F2] font-bold text-sm hover:underline">CLM-4801</a>
  <div class="text-sm opacity-80">Wallet settlements create 2 fintrans for an account</div>
  <div class="text-xs opacity-50 mt-auto">Wallet · Settlement Logic</div>
</div>

<div class="p-4 border border-purple-400 rounded-lg flex flex-col gap-2">
  <div class="flex items-center justify-between">
    <span class="text-xs font-bold px-2 py-0.5 rounded bg-purple-100 text-purple-700">Epic</span>
    <span class="text-xs font-bold px-2 py-0.5 rounded bg-yellow-100 text-yellow-700">In Progress</span>
  </div>
  <a href="https://drivewealth.atlassian.net/browse/CLM-5196" target="_blank" class="text-purple-600 font-bold text-sm hover:underline">CLM-5196</a>
  <div class="text-sm opacity-80">OnePay ACH follow-up items</div>
  <div class="text-xs opacity-50 mt-auto">ACH · OnePay · UAT</div>
</div>

<div class="p-4 border border-red-400 rounded-lg flex flex-col gap-2">
  <div class="flex items-center justify-between">
    <span class="text-xs font-bold px-2 py-0.5 rounded bg-red-100 text-red-600">Bug</span>
    <span class="text-xs font-bold px-2 py-0.5 rounded bg-green-100 text-green-700">Done</span>
  </div>
  <a href="https://drivewealth.atlassian.net/browse/CLM-5207" target="_blank" class="text-red-500 font-bold text-sm hover:underline">CLM-5207</a>
  <div class="text-sm opacity-80">Event redemptions.created fires with Approved status instead of Pending</div>
  <div class="text-xs opacity-50 mt-auto">Redemptions · Events</div>
</div>

</div>

<!--
Concrete examples of QA-DLC being used on real tickets — a story, an epic, and a bug fix.

CLM-4801 - required a new stepdef for calculating the total buys + commissions and sells - commissions were each posted as separate fintrans on customer account once a wallet partner settled their reconciliation report

CLM-5196 - required a new Grafana/Loki utility class and step definition for validating deposit events of type ACH now contained depositBuyingPowerHoldExpires and seasoningPeriodExpires dates, as well as the statusPhase for if Buying Power is being held, or CAFT and CAFW is granted

CLM-5207 - required no new step definitions. The JIRA mentioned did not mention any specific redemption types, but once the agent scanned the code base and found redemption feature files with relevant test cases it knew to cover scenarios for ACH, WIRE, Bulk Funding and Cash Transfer.
-->
