# Sprint 15 plan

## Sprint goal
Improve link reliability and performance for customers while establishing an automated testing and production deployment pipeline.

## Sprint backlog
- S01 (2 pts): Fix the production bug affecting customers with trailing spaces in URLs.
- S23 (1 pt): Fix the blank 404 page to provide a proper error experience.
- S10 (2 pts): Add readiness details requested by the SRE team.
- S14 (3 pts): Fix the slow stats endpoint identified in staging load tests.
- S02 (5 pts): Deliver custom aliases requested by paying customers.
- S16 (5 pts): Establish automated linting and testing in CI.
- S17 (5 pts): Enable production deployment from CI after the pipeline is ready.

## Left out
- S21: Billing depends on API key authentication, and both stories carry high risk.
- S20: API key authentication is a high-risk, eight-point story that needs further investigation.
- S12: Dark mode has low business value compared with the selected customer and reliability work.
- S09: The 13-point Redis migration is high risk and depends on the Redis evaluation spike.

## Definition of Done
- Code is reviewed and merged into the main branch.
- Automated tests pass and no critical defects remain.
- Acceptance criteria are met and verified.
- Documentation is updated where necessary.

## Risks
- The production deployment pipeline may reveal environment or configuration problems.
- The stats performance fix may require additional investigation if staging results differ from expectations.
- Reduced team availability may affect delivery if unexpected work arises.

## Stakeholder questions

**Why is billing not in the sprint?**

Paid plan billing depends on API key authentication, which is an eight-point, high-risk story. Both stories together are too risky to introduce alongside the current sprint commitments, so we should investigate authentication before committing to billing.

**Can't you just add dark mode?**

The team has already committed 23 of its 25 available points. Dark mode has a business value of only 2, so adding another three points would exceed our capacity and displace higher-priority work.
