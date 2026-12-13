---
title: "Beyond the Human in the Loop: Intent-Bound Execution and the Preservation of Human Agency"
description: "What does a human approval actually control? MacTech examines judgment, authorization, and execution in AI workflows and the limits of technical safeguards."
publishedAt: 2026-12-12T20:02:35-05:00
author: MacTech Solutions
issue: 83
kicker: AI & Automation · Human Agency
tags:
  - ai-automation
  - intent-bound-execution
  - ibe
  - cybersecurity
  - human-agency
---

*MacTech Solutions | IBE Research Series No. 001*

## Abstract

As artificial intelligence becomes increasingly capable of executing consequential actions, organizations have adopted human-in-the-loop approval mechanisms to preserve oversight and accountability. However, human participation does not necessarily establish meaningful human control. The information presented to decision-makers, the alternatives available to them, and the mechanisms governing execution all influence the effectiveness of oversight. MacTech Solutions is developing Intent-Bound Execution (IBE), an architectural approach designed to establish enforceable boundaries between human authorization and automated execution. This article examines the rationale for IBE, its relationship to human agency, and the limitations of technical controls in addressing human judgment.

## 1. The limitations of conventional human oversight

Artificial intelligence has moved beyond generating information and recommendations. Increasingly, AI-enabled systems interact with organizational infrastructure, execute workflows, modify software, and initiate consequential actions.

Organizations frequently address the associated risks by introducing human approval requirements. Although these mechanisms establish procedural oversight, they do not necessarily establish meaningful control.

Research by Parasuraman and Manzey (2010) demonstrates that automation bias and complacency can affect both novice and experienced operators. Human decision-makers may accept incorrect recommendations or overlook relevant information when relying excessively on automated systems.

Furthermore, Vaccaro, Almaatouq, and Malone (2024) found that human–AI combinations, on average, performed worse than the better-performing standalone human or AI system across the experiments they examined.

These findings challenge the assumption that incorporating a human into an automated workflow inherently improves outcomes.

## 2. Distinguishing judgment, authorization, and execution

MacTech's IBE research distinguishes three related but separate functions:

- **Judgment:** Evaluating available information, alternatives, uncertainty, and consequences.
- **Authorization:** Establishing what an individual or organization permits a system to perform.
- **Execution:** Performing an action within the established authorization boundary.

Conventional approval workflows may combine these functions without sufficiently distinguishing their respective limitations.

A human may authorize an action after receiving incomplete or misleading information. Alternatively, a human may make a well-informed decision, but the executing system may perform an action that exceeds or differs from the original authorization.

These represent distinct governance problems. Improving judgment does not automatically ensure execution integrity, and securing execution does not guarantee the quality of the underlying judgment.

IBE primarily addresses the latter problem while providing mechanisms intended to support transparency and structured decision-making.

## 3. Intent-Bound Execution

Intent-Bound Execution is an architectural approach under development at MacTech Solutions that treats AI-generated actions as proposals rather than inherently authorized instructions.

The architecture separates the responsibilities of intent owners, AI builders, policy authorities, capability issuers, execution agents, and verifiers.

Under this approach, an AI system should not possess sufficient independent authority to propose a consequential action, approve that action, modify the governing policy, and verify its own performance.

MacTech's IBE architecture incorporates explicit intent contracts, policy evaluation, digitally signed capabilities, independent verification, and structured evidence packages. These mechanisms are intended to constrain execution according to the authority granted by an authorized party.

This separation establishes an important architectural principle: the ability to generate an action must not automatically confer the authority to execute it.

## 4. Meaningful human control

Santoni de Sio and van den Hoven (2018) distinguish between tracking and tracing as conditions of meaningful human control. Tracking concerns responsiveness to relevant human reasons and environmental circumstances, while tracing concerns the ability to connect system outcomes to responsible human actors.

IBE is particularly relevant to the technical dimension of tracing. By associating authorization, execution, verification, and supporting evidence, the architecture seeks to make consequential actions more attributable and reviewable.

However, an authorization record cannot establish whether a person exercised independent judgment, understood the consequences, or possessed sufficient organizational authority to reject a recommendation.

MacTech therefore does not equate cryptographically bound authorization with meaningful human agency. Execution integrity represents one component of a broader governance system.

## 5. Supporting informed decision-making

MacTech's IBE decision profile extends the architecture to structured engineering and acquisition decisions.

Its documented mechanisms include explicit alternatives, evaluation criteria, assumptions, evidence references, bias checks, sensitivity analysis, and designated human approval.

The architecture reserves certain authoritative decisions for designated actors rather than permitting an AI elicitor to establish its own approval conditions.

These controls are designed to make the decision process more transparent and reviewable. They do not independently demonstrate that bias has been eliminated or that the resulting decisions are superior.

Further research is necessary to determine whether such controls improve independent judgment, appropriate reliance on AI, or decision accuracy.

## 6. Implications for cybersecurity

Cybersecurity provides a particularly relevant environment for investigating these questions. Security operations frequently involve incomplete information, time-sensitive decisions, competing operational priorities, and consequential automated actions.

An AI-enabled security platform may recommend isolating an endpoint, modifying an access policy, or initiating a remediation workflow. The organization must evaluate not only whether the recommendation is appropriate but whether execution remains within the authorized scope.

IBE proposes a separation between the intelligence responsible for generating recommendations and the authority responsible for permitting execution.

This approach creates an opportunity to investigate whether execution-bound authorization can improve traceability and reduce unauthorized actions without imposing unacceptable operational delays.

## 7. Conclusion

Meaningful human oversight requires more than human participation. It requires informed judgment, genuine authority, and mechanisms that respect the boundaries of that authority.

Intent-Bound Execution is MacTech Solutions' architectural contribution toward addressing the execution component of this challenge.

Its proposed value lies not in guaranteeing that human decisions are correct, but in providing a technical foundation for examining whether automated systems remain faithful to explicitly granted authorization.

Whether this architecture improves broader human agency, cybersecurity outcomes, or institutional accountability remains an empirical research question.

## Research disclosure

IBE is a MacTech Solutions research and development initiative. This article describes the organization's architectural rationale and documented implementation approach. It is not an independent evaluation or peer-reviewed empirical study. No claim of demonstrated improvements in human judgment, cybersecurity outcomes, or organizational accountability is made.

## References

MacTech Solutions LLC. “Intent-Bound Execution (IBE).” Technical repository documentation. GitHub. `https://github.com/MacTech-Solutions-LLC/ibe`.

MacTech Solutions LLC. “The Decision Profile.” IBE Technical Documentation. `https://github.com/MacTech-Solutions-LLC/ibe/blob/main/docs/decision-profile.md`.

MacTech Solutions LLC. “Trust Boundaries & Separation of Roles.” IBE Technical Documentation. `https://github.com/MacTech-Solutions-LLC/ibe/blob/main/docs/trust-boundaries.md`.

Parasuraman, Raja, and Dietrich H. Manzey. “Complacency and Bias in Human Use of Automation: An Attentional Integration.” *Human Factors* 52, no. 3 (2010): 381–410. [https://doi.org/10.1177/0018720810376055](https://doi.org/10.1177/0018720810376055).

Santoni de Sio, Filippo, and Jeroen van den Hoven. “Meaningful Human Control over Autonomous Systems: A Philosophical Account.” *Frontiers in Robotics and AI* 5 (2018): 15. [https://doi.org/10.3389/frobt.2018.00015](https://doi.org/10.3389/frobt.2018.00015).

Vaccaro, Michelle, Abdullah Almaatouq, and Thomas Malone. “When Combinations of Humans and AI Are Useful: A Systematic Review and Meta-Analysis.” *Nature Human Behaviour* 8 (2024): 2293–2303. [https://doi.org/10.1038/s41562-024-02024-1](https://doi.org/10.1038/s41562-024-02024-1).
