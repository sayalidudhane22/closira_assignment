# Closira AI Support Workflow — Bloom Aesthetics Clinic

> AI Engineering Intern Assignment submission  
> A Python CLI demonstrating a four-stage AI customer support workflow using the Anthropic Claude API.

---

## What This Does

This workflow simulates a complete customer support session for **Bloom Aesthetics Clinic**, a fictional SMB aesthetic clinic. It covers four stages:

| Stage | Description |
|-------|-------------|
| **1. FAQ Answering** | Answers customer questions strictly from the SOP data file |
| **2. Lead Qualification** | Asks 3 structured questions and produces a JSON lead profile |
| **3. Escalation Detection** | Detects complaints, medical questions, anger, scope gaps, and hands off |
| **4. Conversation Summary** | Generates a structured CRM summary at session end |

---

## Project Structure

```
closira/
├── workflow.py              # Main CLI — all four stages
├── sop_data.json            # SOP knowledge base (Bloom Aesthetics Clinic)
├── prompt_design.md         # Full prompt documentation and design decisions
├── escalation_log.json      # Auto-generated; logs all escalations with reasons
├── test_transcripts/
│   ├── transcript_1_in_sop_faq.md
│   ├── transcript_2_out_of_scope.md
│   ├── transcript_3_escalation_angry.md
│   ├── transcript_4_lead_qualification.md
│   └── transcript_5_full_summary.md
└── README.md
```

---

## Setup

### 1. Clone the repo

```bash
git clone <your-repo-url>
cd closira
```

### 2. Install dependencies

```bash
pip install anthropic
```

No other dependencies needed.

### 3. Set your API key

```bash
export ANTHROPIC_API_KEY="sk-ant-..."
```

Or create a `.env` file and load it — the `anthropic` library picks up `ANTHROPIC_API_KEY` automatically.

---

## Running the Workflow

```bash
python workflow.py
```

### CLI Commands

| Input | Action |
|-------|--------|
| Any question | FAQ answering (Stage 1 + 3) |
| `qualify` | Enter lead qualification mode (Stage 2) |
| `summary` | Generate session summary (Stage 4) and exit |
| `quit` | Exit without summary |

### Example Flow

```
You: What does Botox cost?
Bloom: Botox starts from £200 depending on areas treated...

You: qualify
[Bloom asks 3 qualification questions one at a time]

You: summary
[Structured session summary printed]
```

---

## SOP Data

The AI's knowledge is defined entirely in `sop_data.json`. It covers:
- Business name, hours, and closure days
- Services: Botox (£200+), Fillers (£250+), Free Consultation
- Booking channels (WhatsApp, website) and cancellation policy
- Escalation rules: complaints, medical questions, price negotiation, >2 unanswered questions

To adapt this for a different SMB, replace `sop_data.json` with your own data and update the `SOP_TEXT` variable in `workflow.py`.

---

## Model Used

`claude-3-5-haiku-20241022` — chosen for speed and cost-efficiency. Every conversation turn makes **two API calls**:
1. A lightweight escalation/sentiment check
2. The main FAQ response

This dual-call design is intentional — see `prompt_design.md` for full reasoning.

---

## Trade-offs and Known Limitations

| Limitation | Notes |
|------------|-------|
| **2 API calls per turn** | ~2× latency and cost. Acceptable for WhatsApp async; could be collapsed in production with function calling. |
| **No session persistence** | Each run is a fresh session. Escalation log provides continuity for agents. |
| **CLI only** | No frontend or WhatsApp integration. Production would add a webhook layer. |
| **SOP in context** | SOP embedded in the system prompt. Works well at this scale; production would use RAG for larger SOPs. |
| **Sliding context window** | Only last 6 messages sent per turn to control token costs. Long conversations may lose early context. |

---

## Files to Review for Evaluation

1. **`prompt_design.md`** — Full prompt engineering documentation
2. **`workflow.py`** — Core logic (read top-to-bottom; well-commented)
3. **`test_transcripts/`** — One sample per expected behaviour

---

## Video Walkthrough

[Link to video walkthrough — to be added before submission]

The walkthrough covers:
- Running each of the 5 test scenarios live
- Explaining the dual-call escalation design
- Showing the escalation log output
- Discussing trade-offs and production considerations
