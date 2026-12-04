---
name: ab-product-discovery
description: "Validate and improve a product or feature idea before building. Use when the user asks to validate demand, pressure-test an idea, compare alternatives, refine an offer, or design or review a customer experiment."
version: 1.0.0
origin: agentboard
argument-hint: "<idea, target customer, or results from a customer test>"
---

# Product discovery

Use the product-manager role when available. Start from the idea and evidence already in the conversation or a brief the user provides. On a follow-up with new results, update the same brief and revisit the decision. Ask only for details that affect the next step, especially who has the problem and what they do today.

## Understand the problem and alternatives

- State who has the problem, when it appears, how people solve it today, and what it costs them in time, money, or effort. Describe the proposed outcome in one sentence.
- Look for direct competitors, substitutes, and manual workarounds. Use project evidence and targeted research where available. Link sources for claims about alternatives, published prices, and customer complaints. Record what is unknown when sources or tools are unavailable.
- Label evidence by what it supports. Distinguish observed customer behavior, reported customer feedback, public research, and assumptions. Include dates and sample sizes where known. Competitor activity can establish that an alternative exists. Demand for this offer still needs evidence from the target customer.

## Improve the idea

Pressure-test the proposal through three lenses.

1. **Offer.** Is the outcome worth the price, effort, and risk of switching?
2. **Differentiation.** Which specific segment has a reason to choose this over its current workaround? Can we reach that segment?
3. **Product.** What is the smallest experience that delivers the outcome and addresses the strongest objection?

Use simulated buyer reactions only when they help surface objections or improve wording. Treat every reaction as a hypothesis. Keep real customer quotes and observed behavior traceable to their source.

Write a revised pitch that names the customer, outcome, and reason to switch. Explain the most important change and tie it to evidence or an explicit assumption. Pick the one assumption most likely to change the decision if it proves wrong.

## Design and review a real test

- Choose the least costly experiment that directly tests that assumption with the target segment. For problem severity, ask people about the last time it happened and what they did. For usability, observe people attempting the task in a prototype. For willingness to pay, seek commitments to a priced pilot.
- Agree on the method, audience, time box, observed action, and success threshold before collecting data. For example, ask eight qualified prospects to try a priced pilot and look for at least three to commit within two weeks. Set the threshold for the actual project and explain how it will inform the decision.
- Plan the experiment in the brief. Get explicit authorization before contacting participants, publishing, or spending money.
- When results arrive, compare them with the original threshold and report the denominator and material limitations. Record a missed threshold even if new evidence suggests revising the test.
- Recommend **Build** when the evidence supports a scoped first version, **Revise and retest** when evidence is missing or mixed or the pitch needs work, and **Stop** when the evidence rules out the key assumption and there is no plausible narrower version. If the experiment is still pending, give a provisional recommendation and the next action.

## Deliver one discovery brief

Include the target customer and problem, current alternatives and sources, evidence and open assumptions, the revised pitch and rationale, the experiment and its decision threshold, and the recommendation and next action. Use chat by default and save the brief when requested.

If the user approves proceeding with a build, hand the brief to the existing `ab-pm` and Agentboard new-stream workflow. Carry forward the evidence, proposed first version, and remaining risks.

Inspired by [Founder Skill](https://github.com/Jakeschincariol/founder-skill) by Jake Schincariol. [Upstream MIT notice](LICENSE).
