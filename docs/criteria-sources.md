# Where the review criteria come from

The review axes and how far each goes are taken from published guidelines, and each rule stays within what its quotation says.

| Harness rule | Source | Sentence it rests on |
|---|---|---|
| Design is checked first — why `R-A` is the first axis and J1 wins in deduplication | Google, [What to look for in a code review](https://google.github.io/eng-practices/review/reviewer/looking-for.html) | "The most important thing to cover in a review is the overall design of the CL." |
| Concurrency is split out as its own axis (`R-C`) | Same document, Functionality section | "…if there is some sort of **parallel programming** going on in the CL that could theoretically cause deadlocks or race conditions." |
| Wording of the test axis verdict — not "are there tests" but "do they fail when it breaks" | Same document, Tests section | "Will the tests actually fail when the code is broken?" |
| At least one praise must always be written | Same document, Good Things section · [Conventional Comments](https://conventionalcomments.org/) | "If you see something nice in the CL, tell the developer…" · "Try to leave at least one of these comments per review." |
| Verdict wording is not "is this the ideal design" but "does it worsen code health" | Google, [The Standard of Code Review](https://google.github.io/eng-practices/review/reviewer/standard.html) | "reviewers should favor approving a CL once it is in a state where it definitely improves the overall code health of the system being worked on, even if the CL isn't perfect." |
| Taste without evidence goes no higher than `nitpick` | Same document | "On matters of style, the style guide is the absolute authority. Any purely style point (whitespace, etc.) that is not in the style guide is a matter of personal preference." |
| Comment labels — `issue (blocking)` · `suggestion` · `nitpick (non-blocking)` · `praise` | [Conventional Comments](https://conventionalcomments.org/) | Follows the label + parenthesized decoration (blocking / non-blocking) format as is |
| Why the first item of the security axis (`R-I`) is missing authorization | OWASP, [ASVS 5.0.0](https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x17-V8-Authorization.md) V8 Authorization, 8.2.2 (Level 1) | "Verify that the application ensures that data-specific access is restricted to consumers with explicit permissions to specific data items to mitigate insecure direct object reference (IDOR) and broken object level authorization (BOLA)." |
| Basis for treating tokens or credentials left in logs as a defect | [Same standard](https://github.com/OWASP/ASVS/blob/v5.0.0/5.0/en/0x25-V16-Security-Logging-and-Error-Handling.md) V16 Security Logging and Error Handling, 16.2.5 (Level 2) | "Verify that when logging sensitive data, the application enforces logging based on the data's protection level. For example, it may not be allowed to log certain data, such as credentials or payment details. Other data, such as session tokens, may only be logged by being hashed or masked, either in full or partially." |

The test axis does not push hard because its source, *"Ask for unit, integration, or end-to-end tests **as appropriate** for the change."*, offers a choice, so "these tests are missing, so blocking" would go beyond it.

The Google eng-practices repository is archived (last push 2024-09-19); the quotations are from that date. ASVS is not run as a checklist: most of its requirements need configuration and runtime context that a PR diff does not show.

Axis definitions are in [`examples/profiles/`](../examples/profiles/).

## Where the design choices come from

Most of these studies are not about pr-quorum's exact task, so they are reasons for a design, not proof that it works here.

| Design choice | Source | What it says | What it does not show |
|---|---|---|---|
| Judges split the axes | Anthropic, [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) | "LLMs generally perform better when each consideration is handled by a separate LLM call, allowing focused attention on each specific aspect." | General advice, with no figures for code review |
| Judges split the axes | Anthropic, [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | "create clear, structured rubrics to grade each dimension of a task, and then grade each dimension with an isolated LLM-as-judge rather than using one to grade all dimensions" | About grading agent output, not reviewing PRs |
| Judges do not see each other's results | Weng et al., [Do as We Do, Not as You Think](https://arxiv.org/abs/2501.13381), ICLR 2025 | Models that answered correctly alone sometimes switched to a wrong answer after seeing the group's | Reasoning questions, not code review |
| **Against** splitting | Li et al., [When Single Agent Is Enough](https://arxiv.org/abs/2611.23283), 2026 preprint | "SA approaches perform comparably to- and sometimes outperform-MA systems" (SA: single-agent, MA: multi-agent) | Used GPT-4o mini, with LLM judges scoring the comments |
| **Against** splitting | Rajan, [Do Specialist Agents Help Code Verifiers?](https://arxiv.org/abs/2511.16708), 2026 version, AAAI-27 workshop | "Splitting the same judge into four role-prompted specialists does not measurably help under any aggregation" | Pass or fail on functional correctness only, not security or performance |
| **Against** splitting | Anthropic, [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) | "a single LLM call with a single prompt outputting scores from 0.0-1.0 and a pass-fail grade was the most consistent and aligned with human judgements" | About grading research answers |
| A separate challenger reads the code | Huang et al., [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798), ICLR 2024 | "LLMs struggle to self-correct their responses without external feedback, and at times, their performance even degrades after self-correction." | The challenger is also Claude. The paper does not test a second session that opens the code |
| Severity grades | Google, [How to write code review comments](https://google.github.io/eng-practices/review/reviewer/comments.html) | "Consider labeling the severity of your comments, differentiating required changes from guidelines or suggestions." | The four grades and their definitions are pr-quorum's own |
| A script scores the risk | Stureborg et al., [Large Language Models are Inconsistent and Biased Evaluators](https://arxiv.org/abs/2405.01724), 2024 preprint | LLM evaluators show "low 'inter-sample' agreement" | About rating summaries. It also found that finer scales worked better, so it does not support avoiding scores |
| A risk score decides who looks | Abreu et al., Meta, [Moving Faster and Reducing Risk](https://arxiv.org/abs/2410.06351), 2024 preprint | Holding back the riskiest 5% of changes caught 18.7% of those that caused severe incidents | Meta's model learned from past incidents. pr-quorum's points and thresholds were set by hand |

The risk figures in the README come from the repository with the most runs. A PR counts as the cause of a fix PR when `git blame` shows that it wrote at least half of the lines the fix changed.
