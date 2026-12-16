# Roadmap, PRD & Prototype (Module 4)

## Your strategic anchors
- **Persona (M2), who are you solving for?:** A delivery driver who completes and records many stops a day. Their goal is to finish each stop quickly without fighting the app.
- **Primary success metric (M3), your leading indicator:** The share of stops marked delivered in the app rather than by text or phone. The target is a 25% increase over a 4-week pilot.
- **Moment of misery (M2), the specific friction blocking the goal:** Marking one stop delivered takes 3 taps across 3 screens, "in the rain, at a doorstep, with a package in one hand." So drivers text their dispatcher instead, and core actions like Start Route are buried under features most drivers never use.
- **Guardrail metric (M3), what must not drop or break:** Manager CSAT for Reporting must not drop below its current 4.5, so simplifying the app for drivers doesn't hurt the enterprise users who rely on those features.

## Scan the backlog & set a human baseline
- **My instinctive “quick wins” before touching the AI (2 to 3 feature IDs + why):** B1: This targets compliance, which is the low-rated feature drivers actually use
B6: This is the only feature built for drivers and fixes late route updates

## Audit, override & decide
- **Where did you override the AI? (feature + old vs. new score + why):** B1 One-Click Compliance Checklist: Value 2 → 3. I also raised Effort from 3 to 4 because the team is now 2 engineers. The AI said nothing tied compliance to drivers, but my M3 data does: 64% of drivers use it, and they rate it 2.8 (Weak), the only low-rated feature they use heavily. I stopped at 3 because the 14.6-minute figure measures coordinators, and nothing shows compliance stops drivers marking deliveries in the app.
- **Did the AI over-value a Sales/Eng request your M2 interviews don’t support?:** No. It scored B8 Fleet Analytics, the only Sales request, at Value 1, and I agree. My M2 interviews point to the 3-tap delivery flow and a buried Start Route, not a need for more analytics. M3 backs this up: only 3% of drivers use Financial Reporting.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes, B1 Compliance Checklist. 64% of drivers use it but rate it only 2.8, so I raised its Value from 2 to 3. The funnel also shows only 18% of coordinators complete the full workflow, which supports B3 Shift Handoff Wizard and B4 Coordinator Dashboard. I kept those at Value 1 because Velocity's persona is the driver, but they're worth revisiting for coordinators.

## Generate your interactive roadmap
- **My “Now” lane (this sprint), the 2 to 3 quick wins I’ll build first:** 1. One-Tap Mark Delivered (Value 5, Effort 4): replaces the 3 taps across 3 screens that make drivers text their dispatcher, so it directly moves my primary metric. It's a Major Project rather than a Quick Win, but it fixes the core friction.
2. Simplified Driver Home Screen (Value 4, Effort 2, Quick Win): puts Start Route and the current stop first, and hides rarely used features for drivers only.

None of the 10 backlog features fixed the delivery flow, so I added these two from my M2 research.
- **What I cut, and the “no” I’m protecting the scope from:** I cut B5 Step Progress Indicator, B7 AI ETA Display, B8 Fleet Analytics and B10 Coordinator Training. The hardest "no" is to Sales on B8: only 3% of drivers use Financial Reporting, and it would take our 2 engineers away from the delivery flow. Managers keep their current reporting, which protects the 4.5 CSAT guardrail. The other time-sinkers (B2, B3, B4, B6) stay out of the pilot in Later.
- **Prototype/roadmap screenshot link (paste into your deliverables):** https://github.com/eileen0073/pm-final-project/blob/main/04-roadmap/velocity-roadmap.png
