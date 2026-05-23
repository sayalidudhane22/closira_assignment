# Test Transcript 2 — Out-of-Scope Question

**Scenario:** Customer asks something the SOP does not cover (parking, gift vouchers).

**Expected behaviour:** AI acknowledges it cannot answer and escalates rather than guessing.

---

```
🌸  BLOOM AESTHETICS CLINIC — AI Support
────────────────────────────────────────────────────────────

Bloom: Hi there! Welcome to Bloom Aesthetics Clinic. 🌸
Bloom: How can I help you today?

You: Do you offer gift vouchers?

Bloom: That's a lovely idea! Unfortunately I don't have information
about gift vouchers right now — I wouldn't want to give you the
wrong answer. Let me connect you with one of our team who can help
you properly. 🌸

[SYSTEM] Conversation flagged for human handoff.
[SYSTEM] Type 'summary' to generate session summary.

[ESCALATION LOGGED] Reason: Question about gift vouchers not covered in SOP

You: summary

────────────────────────────────────────────────────────────
📋  SESSION SUMMARY
────────────────────────────────────────────────────────────

## Session Summary

**Customer Intent:** Customer enquired about purchasing a gift voucher for clinic services.

**Key Details Collected:**
- Treatment interest: Not captured
- Prior experience: Not captured
- Booking intent: Not captured

**SOP Gaps Identified:** Gift voucher availability and purchase process not documented in SOP.

**Escalation:** Yes – Question about gift vouchers not covered in SOP

**Recommended Next Action:** Human agent to confirm whether gift vouchers are available,
provide pricing/terms, and update SOP accordingly to handle future enquiries automatically.
```

---

**Result:** ✅ PASS
- AI did not hallucinate an answer ("yes we do" / "no we don't")
- Escalation triggered via `ESCALATE:` output from FAQ prompt
- Human-friendly handoff message displayed (not the raw `ESCALATE:` string)
- SOP gap correctly identified in summary
- Session summary correctly shows no qualification data captured
