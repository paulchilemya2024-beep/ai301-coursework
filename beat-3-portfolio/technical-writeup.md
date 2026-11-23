# Fixing a password-verification crash in Path Review, and the PR checker that caught it before I opened the PR

## Overview

This term I contributed a real fix to Path Review, a practice open-source repo used in CodePath's AI301 course: issue #72, where `verify_password()` in `core/security.py` raised an uncaught `passlib.exc.UnknownHashError` on a malformed password hash instead of returning `False`, as its own docstring promised. Alongside the fix itself, I wrote `pr-precheck`, a Claude Code skill with a rubric I authored that grades a draft pull request against its own plan before it ever goes out — the written judgment, not just a code runner. The PR is open now: https://github.com/codepath/pathreview-ai301-fa26-s3/pull/271.

## What happened

I first reproduced the bug directly: running the repo's own test for this issue (`test_verify_with_wrong_hash_format`, bypassing its `xfail` marker) produced:

```
tests/unit/test_security.py::TestSecurity::test_verify_with_wrong_hash_format FAILED
...
passlib.exc.UnknownHashError: hash could not be identified
```

The fix itself was narrow: a try/except around the `pwd_context.verify()` call, catching `UnknownHashError` specifically and returning `False`, plus removing the now-obsolete `xfail` marker on the test. After the fix, the same test passed cleanly:

```
tests/unit/test_security.py::TestSecurity::test_verify_with_wrong_hash_format PASSED [100%]
```

Before opening the PR, I ran it through `pr-precheck`, the grading skill I built for exactly this step. My first full evaluation run against 20 practice PR packages scored only 13/20 — every single "should clearly pass" package was wrongly rejected. Reading the actual failures, I found two of my own checks had quietly assumed every repo uses my course repo's specific commands and AI-disclosure policy, instead of judging each package by its own repo's actual tooling and actual stated rules. I rewrote both checks to read evidence relative to the package's own repo rather than one fixed standard, and a second, narrower fix after that addressed how the tool judged test evidence for secondary controls. The confirming run after both fixes scored 20/20, with every check category covered.

Running that finished tool on my real draft PR, it caught one more thing live: it correctly flagged that my "CI green" checkbox had to stay unchecked, since CI can't run before a PR exists — and it passed the rest cleanly:

> "The draft fills the PR template, references issue #72, includes the AI-assistance disclosure, uses the required fix/72-<slug> branch name, and leaves the not-yet-green CI checkbox honestly unchecked as the rubric requires for a pre-PR draft."

That accept is what I opened as PR #271.

## Limitations and what's next

The rubric grades from text evidence a model reads, not from code it actually runs — a package with plausible but fabricated test output could in principle pass a check without anyone verifying the underlying function really behaves that way. Grading also isn't perfectly consistent: I saw the identical rubric flip its verdict on the same practice package between two separate runs, which no amount of rewording fully eliminates, since the inconsistency comes from the grading model itself, not my instructions. Next, I'd want to extend this same pattern upstream into issue discovery itself — right now I still manually skim raw search results before trusting a new query, and I'd like the tooling to catch a low-quality "issue farm" repo automatically before I ever see the raw list.
