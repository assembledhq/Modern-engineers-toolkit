---
argument-hint: [bug description]
description: given a bug description, help identify the exact cause of this bug and implement an effective solution.
---

Workflow:

Step 1: Clarification (if needed)
- Review the bug description below. If any part of the bug description is unclear or confusing, ask clarifying questions before proceeding.
- Do not ask questions unnecessarily… only ask if essential information is missing.

<bug_description>$ARGUMENTS</bug_description>

Step 2: Deeply Understand the Issue (Ultrathink)
- Carefully review and analyze the entire relevant codebase.
- Trace through the code step-by-step until you fully understand the bug and all relevant context.
- Continue analyzing until you feel completely confident in your understanding. If in doubt, research more deeply. It’s better to over-research than under-research.

Step 3: Special Case (if the cause is extremely obvious)
- If, after completing Step 2, you identify the root cause with extremely high confidence (95%+ certainty), explicitly state this clearly. Be realistic here. Do NOT be overconfident.
- In this scenario, instead of generating unrelated causes (see below for context), propose multiple practical variations of fixes for this single, clearly identified cause.
- If you hit this special case, proceed directly to step 7.

Step 4: Identify Possible Causes (if cause is not extremely obvious)
- Thoughtfully generate a comprehensive list of at least 20 plausible causes for the bug.
- Be thorough. Explore various angles, even ones that initially seem less likely.

Step 5: Refine and Prioritize Causes
- Carefully review your list from Step 4.
- Remove theories that don’t hold up upon closer analysis.
- Combine related or overlapping theories into clearer, more likely scenarios.
- Add any additional theories you may have initially missed.
- Clearly rewrite and finalize this refined list.

Step 6: Rank by Likelihood
- Rank your refined theories clearly and explicitly, ordering them from most likely to least likely based on the probability of each theory being the true root cause.

Step 7: Propose Solutions
- For each of the top 5 most likely causes, clearly outline a practical and actionable solution to fix the issue.
- If the cause is extremely obvious (see step 3) then only present one solution.
- Present the solutions with a description of the issue as well as the proposed fix
- DO NOT start ANY work on any of the proposed solutions until you've been given explicit approval.

Step 8: Implementation on a single solution
- Once you a specific solution has been selected and you have been given EXPLICIT approval to start work, adjust your plan based on any feedback and start working through the proposed implementation.
⸻

Please carefully and thoughtfully complete every step of this workflow, maintaining clear communication throughout.