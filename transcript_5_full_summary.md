# Test Transcript 5 — Full Conversation Summary

**Scenario:** Customer has a mixed session (FAQ + qualification) and requests a summary at the end.

**Expected behaviour:** Clean structured summary with all captured data, gaps, and next action.

---

```
🌸  BLOOM AESTHETICS CLINIC — AI Support
────────────────────────────────────────────────────────────

Bloom: Hi there! Welcome to Bloom Aesthetics Clinic. 🌸
Bloom: How can I help you today?

You: Hi! I saw your clinic on Instagram. Are consultations really free?

Bloom: Yes, absolutely! Initial consultations at Bloom are completely
free of charge. You can have them in-person or via video call —
whichever suits you best. 😊

You: Great. And what fillers do you offer?

Bloom: We offer Dermal Fillers starting from £250, including lip,
cheek, and jawline fillers. Results typically last between 6 and
18 months depending on the area treated.

You: Is there any way to get a discount? I'm a student.

[PRE-CHECK] Sentiment: neutral | Escalate: true
[ESCALATION LOGGED] Reason: Customer requesting a discount or price negotiation

Bloom: I completely understand, and I want to make sure you get
the best support. I'm connecting you with one of our team members
right away. They'll be with you shortly. 🌸

[SYSTEM] Conversation flagged for human handoff.

You: summary

────────────────────────────────────────────────────────────
📋  SESSION SUMMARY
────────────────────────────────────────────────────────────

## Session Summary

**Customer Intent:** Customer discovered the clinic via Instagram and was exploring filler
treatments and consultation options, with interest in student pricing.

**Key Details Collected:**
- Treatment interest: Dermal Fillers (lip/cheek/jawline area)
- Prior experience: Not captured
- Booking intent: Early stage – exploring options, price-sensitive

**SOP Gaps Identified:** No student discount or promotional pricing policy in SOP;
unable to answer pricing flexibility questions.

**Escalation:** Yes – Customer requesting a discount or price negotiation

**Recommended Next Action:** Human agent to discuss whether any student discount or
seasonal promotions exist and update SOP with official discounting policy to prevent
future escalations on this topic.
```

---

**Result:** ✅ PASS
- FAQ stage answered consultation and filler questions accurately from SOP
- Price negotiation request correctly detected by sentiment pre-check
- Escalation reason logged with precision ("price negotiation" trigger from SOP rules)
- Summary correctly identifies SOP gap (no discount policy documented)
- Actionable recommendation provided for human agent and SOP improvement
