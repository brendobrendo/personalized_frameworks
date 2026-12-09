# Project inventory

This inventory records what the repository documents as of 2026-12-06. Status descriptions reflect the available notes. Proposed next steps are options for evaluation.

## Agent Smith financial-data workflow

- **Apparent status.** Implementation notes describe a transaction import and database migration, legacy and newer interfaces, and an endpoint returning a placeholder during development. Current deployment and end-to-end behavior are unknown.
- **Objective.** Make imported transactions reliable and available to the application and AI clients for personal financial analysis.
- **Open questions.** Which data paths and frontend contracts are in use? How are checking records, transaction signs, duplicates, categories, and statement boundaries handled? Is the Plaid integration implemented or exploratory?
- **Potential next step.** Check the implementation against the documented pipeline. Demonstrate one end-to-end import and statement reconciliation with synthetic data, then record the verified contract and remaining integration work.
- **Evidence.** [Financial data notes](Agent_Smith/financial_data_structures.md) · [Checking adapter excerpt](Financial_Advisor_Questions/customer_framework_2.md) · [Plaid flow notes](Agent_Smith/plaid_authentication_flow.md)

## Toastmasters Pathways Progress Engine

- **Apparent status.** A pilot proposal and outreach workflow are documented. The tone guide is a template. Pilot execution, baseline, and results are unknown.
- **Objective.** Increase Pathways speeches and level completions while keeping weekly education administration at 15 minutes or less.
- **Open questions.** Is Phase 1 a nudge workflow, a progress dashboard, or a phased combination? What source establishes logged progress? Can the workflow reach members without an existing email thread?
- **Potential next step.** Choose the pilot scope and capture a baseline. Define separate measures for speaking activity, logged projects, completed levels, and admin time. Review sample drafts with synthetic roster data before evaluating a live pilot.
- **Evidence.** [Pilot plan](toastmaster_speeches/personal_assistant.md) · [Outreach workflow](Agent_Smith/nudging_members_for_pathways_progress.md) · [Tone guide](Agent_Smith/club_voice_and_tone.md)

## Toastmasters role scheduling

- **Apparent status.** A speech retrospective reports that officers accepted a redesign using Sheets, templates, and email. Current usage, ownership, and time savings are unknown.
- **Objective.** Reduce scheduling work with a familiar experience for club members and a workable handoff for officers.
- **Open questions.** Who maintains the workflow today? Can another officer run it and recover the manual process?
- **Potential next step.** If still in use, validate the handoff with another officer and record the minimum steps and manual fallback.
- **Evidence.** [Scheduling retrospective](toastmaster_speeches/build_dont_battle.md)

## Market and payment-network research

- **Apparent status.** Dated economic releases, bank earnings notes, and a payments brief exist. A recurring cadence and audience are unknown.
- **Objective inferred from the notes.** Connect macro releases and payment infrastructure changes to practical implications for banking.
- **Open questions.** Which decisions should a briefing inform? What indicators recur across issues? How will revisions and confidence in causal claims be recorded?
- **Potential next step.** Use the next issue to test a recurring format that records the primary source, observation period, interpretation, and what would change the conclusion.
- **Evidence.** [Weekly market summaries](The_Market/Monthly_Market_Reports/Weekly%20Summaries/) · [Yield-curve framework](SIE_Exam_Prep/Daily_treasury_yield_curve_analysis_framework.md) · [Payments briefing](Weekly_Briefing_Payment_Networks_News/2026_11_02)

## Banking practice and securities study

- **Apparent status.** Question banks, workflows, practice cases, and SIE study notes are documented. Current study schedule, workplace adoption, and results are unknown.
- **Objective inferred from the notes.** Improve customer discovery, communication, referral judgment, and understanding of securities markets.
- **Open questions.** Which skill is the current priority? Which notes are practice material, and which reflect procedures that require current verification?
- **Potential next step.** Run a synthetic customer scenario through discovery, a follow-up question, and a referral decision. Capture what information changed the next step and select one skill to practice again.
- **Evidence.** [Relationship framework](Financial_Advisor_Questions/customer_relationship_framework.md) · [Customer archetypes](customer_archetypes/) · [SIE questions](SIE_Exam_Prep/questions.md)

## Speech writing and storytelling

- **Apparent status.** Drafts, outlines, and revision notes cover history, technology, leadership, and fiction. Delivery dates and current priorities are unknown. The Searles Castle notes explicitly record unresolved creative decisions.
- **Objective inferred from the notes.** Develop speeches that make complex systems or leadership lessons understandable through concrete scenes.
- **Open questions.** Which draft is next for delivery? Which version is authoritative for rehearsal? What still needs fact-checking or revision?
- **Potential next step.** Identify the rehearsal draft and its audience and time target. Record which claims need sources and which scenes are dramatized.
- **Evidence.** [Speech collection](toastmaster_speeches/) · [Searles Castle](toastmaster_speeches/searles_castle.md) · [Storytelling techniques](storytelling_techniques.md)
