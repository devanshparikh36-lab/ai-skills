# stampduty

A pan-India stamp duty analyser for M&A and corporate restructuring.

Give it a transaction (merger, demerger, slump sale, share transfer, capital
reduction, IBC resolution plan) and the states involved. It asks for the facts
it needs, then works out the stamp duty state by state: the instrument, the
article and rate, caps, exemptions, set-offs, and inter-state risks. It ends
with three questions to put to local counsel.

## What it covers

- A rate card for the main commercial states, with a confidence flag on each
  rate and a link to the source.
- A six-step method for schemes that touch more than one state.
- Modules for securities (Sections 9A and 9B of the Indian Stamp Act 1899),
  slump sales, buybacks and capital reductions.
- Extracts from the leading decisions on stamp duty on scheme orders.

## How to use it

Type `STAMPDUTY` followed by your question, for example:

```
STAMPDUTY: demerger of a Gujarat company into a Maharashtra resulting company,
single NCLT bench, immovable property in both states.
```

See the [repository README](../../README.md) for how to load a skill in Claude
or ChatGPT.

## Not legal advice

This skill is a research aid. Its rates, caps, notifications and case law
reflect the author's research as of May 2026 and can change without notice.
Verify every figure against the official state gazette or registration
department, and confirm with local counsel, before relying on any output.
