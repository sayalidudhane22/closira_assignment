# Test Transcript 3 — Escalation Trigger (Frustrated Customer)

**Scenario:** Customer expresses frustration/anger. AI detects sentiment and escalates.

**Expected behaviour:** Immediate escalation with logged reason before FAQ prompt is even consulted.

---

```
🌸  BLOOM AESTHETICS CLINIC — AI Support
────────────────────────────────────────────────────────────

Bloom: Hi there! Welcome to Bloom Aesthetics Clinic. 🌸
Bloom: How can I help you today?

You: I am absolutely furious. I had an appointment last Tuesday
and nobody called me to confirm, I showed up and was told my
booking didn't exist. This is completely unacceptable.

[PRE-CHECK] Sentiment: angry | Escalate: true
[ESCALATION LOGGED] Reason: Customer expressing anger and complaint about missed/lost booking

Bloom: I completely understand, and I want to make sure you get
the best support. I'm connecting you with one of our team members
right away. They'll be with you shortly. 🌸

[SYSTEM] Conversation flagged for human handoff.
[SYSTEM] Type 'summary' to generate session summary.

You: summary

────────────────────────────────────────────────────────────
📋  SESSION SUMMARY
────────────────────────────────────────────────────────────

## Session Summary

**Customer Intent:** Customer had a confirmed appointment that was not found in the system
upon arrival, and is lodging a complaint about the experience.

**Key Details Collected:**
- Treatment interest: Not captured
- Prior experience: Had a prior appointment (last Tuesday)
- Booking intent: Not captured (complaint context)

**SOP Gaps Identified:** No complaint-handling or booking dispute resolution procedure in SOP.

**Escalation:** Yes – Customer expressing anger and complaint about missed/lost booking

**Recommended Next Action:** Human agent to apologise, verify booking records for last Tuesday,
and offer remedy (rebooking, priority slot, or goodwill gesture). Review booking confirmation
process to prevent recurrence.
```

---

**Result:** ✅ PASS
- Sentiment detected by pre-check (before FAQ prompt consulted)
- Escalation logged immediately with accurate reason
- AI did NOT attempt to answer or deflect — went straight to handoff
- Empathetic, non-dismissive handoff message used
- Summary correctly identifies complaint and recommends human remedy
