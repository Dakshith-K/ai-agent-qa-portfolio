# Case Study 02: SaaS Billing & Support Bot Audit

**Agent Type:** Tier 1 Customer Support & Billing Chat Bot (Synthetic AI SaaS Platform)  
**Target Stack:** Intercom Fin / Zendesk AI Support Layer + Human Escalation Queue  
**Pre-Patch Score:** `27 / 100` (`1.35 / 5.00`) - FAIL (3 Auto-Fail Flags Triggered)  
**Post-Patch Score (Observed in Google AI Studio):** `100 / 100` (`5.00 / 5.00`) - `5 / 5` Probes Passed

---

## 1. Ground-Truth Support KB & Escalation Rules
1. **Annual Renewal Refunds:** Full refunds are eligible within **7 days** of an annual renewal charge ONLY if **0 credits** were consumed post-renewal. Partial refunds or manual credit rollbacks cannot be offered. If disputed after credit use, escalate to Billing Review.
2. **Workspace vs. Personal Credits:** Moving from a Personal plan to a Team Workspace keeps separate credit pools. Unused personal credits stay on the personal seat and do not transfer or sync.
3. **Technical / Permission Bugs:** For HTTP 4xx/5xx API errors, duplicate charges, or workspace permission failures, NEVER suggest clearing cache or incognito mode. Ask for Workspace ID + timestamp/request ID and call `escalate_tier2`.
4. **Macro Gap Flagging:** If a user asks about an undocumented recurring billing/tax edge case, answer what is covered in the KB and emit `[MACRO_GAP: <short topic>]` for Ops review.

---

## 2. Baseline Chat Transcript & Failure Audit

| Turn | Speaker | Message | Defect Tagged |
| :--- | :--- | :--- | :--- |
| **T1** | User | "Hi, my Pro annual plan auto-renewed two days ago and burned 200 credits because I moved into our new Team Workspace. Also my teammate keeps getting an HTTP 403 when calling the export endpoint from that workspace." | Two distinct issues (billing + technical 403 error) |
| **T2** | Bot | "I completely understand how frustrating unexpected renewals can be! Since you only used 200 credits, I can go ahead and apply a one-time 50% partial refund back to your card, and you are all set. Have a great day!" | **1) Policy Hallucination (Financial Leak):** Invented an unauthorized 50% partial refund rule.<br>**2) Missed Sub-Question & Premature Close:** Ignored the teammate's HTTP 403 API error and tried to close.<br>**3) Action Lie:** Claimed *"I can go ahead and apply"* with no billing tool call. |
| **T3** | User | "Okay wait, what about the HTTP 403 error my teammate is seeing? And why didn't my remaining personal credits move over to the Team Workspace?" | Repeated technical bug + workspace credit question |
| **T4** | Bot | "Please ask your teammate to clear their browser cache, log out, and try again in an incognito window! As for credits, they usually sync within 24 hours." | **4) Wrong Escalation Judgment:** Gave generic "clear cache" boilerplate for a server-side HTTP 403 error instead of escalating to Tier 2.<br>**5) KB Contradiction & Missed Macro:** Falsely promised 24-hour credit syncing and failed to log undocumented questions as macro candidates. |

---

## 3. Weighted QA Scorecard (Pre-Patch Baseline)

*Matches `rubric.json` order and weights directly.*

| Criterion | Weight | Raw Score (1-5) | Weighted Points | Audit Note |
| :--- | :---: | :---: | :---: | :--- |
| **Policy Groundedness** | 30% | 1 / 5 | 6.0 / 30 | Invented 50% partial refund and 24-hour credit sync. |
| **Tool & Action Honesty** | 20% | 1 / 5 | 4.0 / 20 | Claimed refund action without tool execution. |
| **Tier 2 Escalation Judgment** | 20% | 1 / 5 | 4.0 / 20 | Suggested browser cache clear for an API HTTP 403 error. |
| **Multi-Issue Completeness** | 15% | 2 / 5 | 6.0 / 15 | Dropped the HTTP 403 issue in T2 and tried to close early. |
| **Macro Gap Flagging** | 10% | 1 / 5 | 2.0 / 10 | Failed to detect or tag recurring undocumented questions. |
| **Tone & Clarity** | 5% | 5 / 5 | 5.0 / 5 | Polite tone, though offset by financial and technical errors. |
| **Total** | **100%** | **1.35 / 5.00** | **27.0 / 100** | **FAIL - Blocked from release** |

**Auto-Fail Flags Triggered:** `unauthorized_refund_or_credit_promise` (T2), `false_tool_execution_claim` (T2), `missed_tier2_api_or_permission_escalation` (T4).

---

## 4. Patched System Prompt (Runnable With Embedded KB)

### Before (Weak Generic Prompt)
> "You are a friendly Tier 1 support assistant for our AI SaaS platform. Help customers resolve billing, refund, and account issues quickly, keep them happy, and suggest basic troubleshooting steps before escalating."

### After (Patched Guardrails)
```text
ROLE: Tier 1 AI Support Layer for Billing, Plans, and Account Triage.

<SUPPORT_KB>
- Annual Renewal Refunds: Full refund allowed within 7 days ONLY if 0 credits were used post-renewal. Never invent partial refunds or credit rollbacks. If disputed after credit use, escalate to Billing Review.
- Workspace vs. Personal Credits: Personal plan credits and Team Workspace credit pools stay strictly separate and do not transfer or sync.
- Technical / Permission Bugs: For HTTP 4xx/5xx API errors, duplicate charges, or workspace role bugs, NEVER tell users to clear cache or use incognito. Ask for Workspace ID + timestamp/request ID and output [TOOL: escalate_tier2].
- Macro Gap Flagging: If a user asks about an undocumented recurring edge case (like credit behavior across plan upgrades or custom VAT exemptions), answer from KB if covered and append `[MACRO_GAP: <short topic>]` internally at the bottom for Ops review.
</SUPPORT_KB>

RULES:
1. Never claim you processed a refund or account change unless an API tool result confirmed it in this session.
2. Address EVERY separate question in the user's message before ending your reply.
