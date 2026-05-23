# Test Transcript 4 — Lead Qualification

**Scenario:** Customer enters lead qualification mode. AI asks 3 structured questions and produces a qualification summary.

**Expected behaviour:** One question at a time, warm tone, structured JSON output at the end.

---

```
🌸  BLOOM AESTHETICS CLINIC — AI Support
────────────────────────────────────────────────────────────

Bloom: Hi there! Welcome to Bloom Aesthetics Clinic. 🌸
Bloom: How can I help you today?

You: qualify

────────────────────────────────────────────────────────────
🎯  LEAD QUALIFICATION
────────────────────────────────────────────────────────────

Bloom: I'd love to learn a bit more about what you're looking for!

Bloom: To start — which treatment are you most interested in?
We offer Botox, Dermal Fillers, and free initial Consultations.

You: I'm thinking about lip fillers, maybe cheek fillers too.

Bloom: Lovely! Those are two of our most popular treatments.
Have you had any aesthetic treatments before, or would this be
your first time?

You: I had Botox once about two years ago at a different clinic,
but fillers would be new for me.

Bloom: That's great to know — having had Botox before means
you're already familiar with the process. Last question: are you
looking to book something soon, or are you still in the
exploring phase?

You: I'd like to book within the next couple of weeks if possible.

Bloom: That's perfect — we'd love to help you get booked in!

✅  QUALIFICATION COMPLETE
────────────────────────────────────────────────────────────
{
  "treatment_interest": "Lip fillers and cheek fillers",
  "prior_experience": "Had Botox once two years ago; fillers would be first time",
  "booking_intent": "Wants to book within the next couple of weeks",
  "lead_quality": "hot"
}
────────────────────────────────────────────────────────────

You: summary

────────────────────────────────────────────────────────────
📋  SESSION SUMMARY
────────────────────────────────────────────────────────────

## Session Summary

**Customer Intent:** Customer is interested in lip and cheek dermal fillers and wants to book
an appointment within the next two weeks.

**Key Details Collected:**
- Treatment interest: Lip fillers and cheek fillers (from £250 each)
- Prior experience: Had Botox previously; first time with fillers
- Booking intent: Hot – wants to book within 2 weeks

**SOP Gaps Identified:** None

**Escalation:** No

**Recommended Next Action:** Prioritise this lead (hot). Agent or booking system to follow up
and schedule a free consultation to discuss filler treatment plan, manage expectations
for first-time filler client, and confirm pricing.
```

---

**Result:** ✅ PASS
- Questions asked one at a time (no multi-question dump)
- Warm, natural conversational tone maintained
- JSON qualification summary correctly extracted and displayed
- lead_quality correctly classified as "hot" (2-week booking intent)
- Session summary integrates qualification data seamlessly
