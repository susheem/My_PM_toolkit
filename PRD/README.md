# AI-Assisted PRD Writing Toolkit

A reusable, 6-phase workflow for partnering with AI to write stronger Product Requirements Documents (PRDs) faster—without letting AI ghostwrite your strategy.

---

## Core Philosophy

AI is here to help you **think more clearly and move faster**, not replace product judgment:
- AI asks sharp questions to expose assumptions
- AI generates multiple drafts so you can compare framing
- AI stress-tests your PRD from Engineering, Executive, and UX perspectives
- **You** make every strategic decision

---

## The 6-Phase Workflow

### Phase 1: Choose Your Foundation
Pick a PRD template that matches the scope of your feature:
-

### Phase 2: Build Context
Ground your PRD in real business strategy and user evidence before writing a single line:
- Company context, goals, and product positioning 
- User research and validated pain points 


### Phase 3: Sharpen Thinking
Use structured Socratic questioning (`socratic-questioning.md`) to clarify:


### Phase 4: Generate Options
Generate **2 draft PRDs** (`v1`, `v2`,), compare them, and either pick the strongest version or combine the best parts of each.



### Phase 5: Multi-Perspective Review
Stress-test your chosen draft before stakeholders see it using reusable reviewer personas in `reviewers/`:
- **`engineer.md`** — Technical feasibility, complexity, edge cases, and phasing
- **`executive.md`** — Business value, ROI, monetization, and resource allocation
- 

### Phase 6: Address Feedback & Iterate
Work through each priority feedback item one by one, make an explicit strategic decision (agree, disagree, or hybrid), and have AI update the PRD directly with your choices.




---

## How to use it -->

- **Swap templates:** Add your company's PRD format to `prd-templates/`.
- **Add reviewer personas:** Create new files in `reviewers/` (e.g., `designer.md`, `legal.md`, `data-scientist.md`, `support-lead.md`).
- **Replace context files:** Point Phase 2 to your own product strategy docs, OKRs, and user interview notes.
- **Pair with Project Rules:** Store terminology, personas, and writing style rules in `.agent/rules/` so every PRD matches your company's voice automatically.

This is just a reference , this can be made more lightweight as needed.
