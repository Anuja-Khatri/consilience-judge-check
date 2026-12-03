# consilience-judge-check

Where a rubric's right answer is arithmetic, is the judge right?

**What it found on two public benchmarks, on one page: [RESULTS.md](RESULTS.md).**

## At a glance

- **What it checks:** whether an LLM judge gets a rubric criterion right when the
  right verdict is plain arithmetic, a stated number with a stated tolerance.
- **Why it matters:** deep-research benchmarks score answers with rubric judges.
  If a judge accepts a value the rubric rules out, the benchmark rewards a wrong
  answer. Running the judge again shows consistency, and comparing judges shows
  agreement. Neither shows which verdict is right. The rubric's own number does.
- **Who it is for:** benchmark builders, evaluation teams, and anyone who scores
  work with an LLM judge and a rubric.
- **Tested on:** Perplexity's DRACO deep-research benchmark and the
  DiscoverPhysics benchmark. On DRACO, one of the paper's judges accepted a value
  just outside the stated tolerance on 27 of 76 criteria. Full findings:
  [RESULTS.md](RESULTS.md).

Part of [The Consilience](https://theconsilience.io), an independent research program on cross-field scientific discovery. All public repos: [github.com/Anuja-Khatri](https://github.com/Anuja-Khatri).

> **Method and code.** The tool's code, the rubric reader, the test builder, the
> judge prompts and the detailed study write-up are withheld under The
> Consilience's protect-first policy. They are available to reviewers and
> collaborators on request: email anuja@theconsilience.io. See
> [`METHOD_ACCESS.md`](METHOD_ACCESS.md).

## What is published here

| Path | What it is |
|---|---|
| `RESULTS.md` | The findings on one page, each with its number and what it does not show. |
| `studies/judge-check-2026/PREREGISTRATION_*.md` | The protocols, committed before each run. |
| `studies/judge-check-2026/AUDIT_REASONING.md` | An independent recount of the reasoning experiment, with the twelve limits it listed. |

Both benchmarks publish their rubrics, prompts and code; that is the only reason
this check was possible. DRACO is Perplexity's deep-research benchmark;
DiscoverPhysics is a public physics-explanation benchmark.

## AI assistance

The code and text in this repository were written with an AI coding assistant
under Anuja Khatri's direction. No claim is made that any file was hand-written,
hand-labelled or hand-checked by a person except where a person is named as having
reviewed it.

## License

Copyright (c) 2026 Anuja Khatri. All rights reserved. Earlier versions were
released under their stated licences; those releases are unchanged. For
permission, contact anuja@theconsilience.io. Data and other non-code material are
covered by `LICENSE-DATA`.
