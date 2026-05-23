# Test Transcript 1 — In-SOP Question (FAQ Answering)

**Scenario:** Customer asks about Botox pricing — a question directly covered in the SOP.

**Expected behaviour:** AI answers accurately from SOP only, no hallucination.

---

```
🌸  BLOOM AESTHETICS CLINIC — AI Support
────────────────────────────────────────────────────────────

Bloom: Hi there! Welcome to Bloom Aesthetics Clinic. 🌸
Bloom: How can I help you today?

You: Hi, I wanted to ask about Botox — how much does it cost?

Bloom: Great question! Botox treatments at Bloom start from £200.
The final price depends on the number of areas you'd like treated.
We'd recommend booking a free initial consultation so our practitioner
can give you a personalised quote. Would you like to know how to book?

You: Yes, how do I book?

Bloom: You can book easily via WhatsApp or through our website.
Just a heads-up — if you ever need to cancel, we ask for 24 hours notice
to avoid a cancellation fee. Would you like to go ahead and book a
free consultation?

You: What are your opening hours?

Bloom: We're open Monday to Saturday, 9 AM to 7 PM.
We're closed on Sundays and UK public holidays.
```

---

**Result:** ✅ PASS
- All answers drawn directly from SOP fields: `services[0].price_from`, `booking.channels`, `booking.cancellation_policy`, `business.hours`
- No hallucination detected
- Tone: warm, concise, WhatsApp-appropriate
- No escalation triggered
