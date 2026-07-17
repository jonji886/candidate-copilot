# JD Analysis

Use this workflow when reading a JD from `boss-agent-cli` or pasted text.

1. Extract role, company, city, work style, responsibilities, requirements, and salary if present.
2. Check hard constraints first.
3. Compare JD evidence against candidate facts.
4. Return one of three outcomes: `优先申请`, `有条件申请`, `跳过`.
5. Produce up to 3 clarifying questions only if they affect the application decision.

If the JD is weakly structured, preserve the original text and explain the uncertainty.
