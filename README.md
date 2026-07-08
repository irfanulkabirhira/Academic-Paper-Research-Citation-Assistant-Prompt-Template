# 📚 Academic Paper Research & Citation Assistant — Prompt Template

A reusable, battle-tested prompt template for working with LLMs (Claude, GPT, Gemini, etc.) on academic paper writing — specifically for finding, verifying, and citing **real, non-fabricated literature** section by section.

Built out of a real end-to-end survey paper writing process, where every rule here existed because it caught a real mistake — duplicate citations, fabricated dataset names, unverifiable author lists, and placeholder benchmark numbers that could have ended up in a submitted paper if left unchecked.

---

## 🎯 Why this exists

LLMs are genuinely useful for literature review and citation work, but they will confidently generate citations that **look real but aren't** — plausible author names, plausible journal names, plausible DOIs — unless explicitly forced to verify everything through search and to flag uncertainty instead of papering over it.

This template exists to make that behavior the default, not something you have to fight for in every conversation.

---

## 🚀 Quick Start

1. Copy the contents of [`prompt_template.md`](./prompt_template.md)
2. Fill in the bracketed `[ ]` placeholders with your paper's specifics
3. Paste it as your **first message** in a new conversation with your LLM of choice (works best with models that have live web search — e.g. Claude, GPT-4/5 with browsing, Perplexity)
4. Work through your paper **one subsection at a time**, confirming each before moving to the next

---

## ✅ What this template enforces

| Rule | Why it matters |
|---|---|
| **Verify every citation via search** | Prevents fabricated papers, fake DOIs, invented author lists |
| **Explicit recency window** | Keeps literature current for fast-moving fields, without excluding foundational/dataset citations that are *supposed* to be older |
| **Excludable publishers** | Lets you enforce venue-quality constraints (e.g. "no MDPI") consistently across the whole paper |
| **No fabrication, ever** | If a real source can't be found, the model must say so — not invent a plausible one |
| **Full BibTeX every time** | No "I'll add the citation later" — every claim ships with its reference, immediately |
| **One subsection at a time** | Keeps quality high and catches errors early, instead of discovering problems 10 pages later |
| **Complete deliverables, not fragments** | Every response includes full text + tables + BibTeX together, ready to paste |
| **Cross-reference tracking** | Flags when a renamed/removed citation is still used elsewhere (tables, other sections) |
| **Honest uncertainty flags** | Distinguishes "fully verified" from "found it, but double-check the author list" |
| **Fabricated-data detection for tables/figures** | Catches invented dataset names, fake benchmark numbers, and placeholder results before they get cited as real |

---

## 📁 Repository Structure

```
.
├── README.md                                    # this file
└── prompt_template.md                           # the reusable prompt
```

---

## 🛠️ Customization Guide

The template has a few key variables you should adjust per paper:

- **Recency window** — tighten for fast-moving fields (e.g., 2023–2026 for AI/ML), loosen for slower fields (e.g., 2015–2026 for theory-heavy math/physics)
- **Excluded publishers** — leave blank if venue quality isn't a constraint for your target journal, or specify exclusions (MDPI, predatory journals, etc.)
- **Working style** — the "one subsection at a time" rule is a strong recommendation; for shorter papers you may prefer whole-section-at-once instead

---

## ⚠️ Important limitations (read before relying on this)

- **This template does not make citation fabrication impossible — it makes it much less likely.** Always spot-check citations yourself, especially author lists and exact figures/statistics, before final submission.
- **Works best with models that have real-time web search enabled.** Without search, no amount of prompting can make an LLM verify a paper actually exists.
- **Does not replace your own literature review judgment.** Treat the LLM as a fast first-pass research assistant, not a substitute for actually reading the papers it finds.
- Some papers found via search snippets may have **incomplete metadata** (truncated author lists, unclear final publication venue for preprints). The template is designed to flag these explicitly — don't skip the flagged items list.

---

## 🤝 Contributing

Found a failure mode this template doesn't catch? Open an issue or PR with:
1. What went wrong (e.g., "model still fabricated a DOI despite Rule 1")
2. The prompt addition that would have prevented it

---

## 📄 License

[Choose a license — e.g. MIT — or leave unlicensed if this is just for personal/academic use]

---

*Built from real experience writing a peer-reviewed survey paper on quantum sensing and wearable technologies in smart healthcare, 2026.*
