Contribution Number: 1
Student: Paul Chilemya
GitHub Username: paulchilemya2024-beep
Issue: https://github.com/Altinn/altinn-studio/issues/12123
Pull Request: none opened

## Toolkit

Unit 5: Built issue-scout, extending my Unit 1 issue-select rubric with automated GitHub search and ranking.

I built issue-scout by merging my existing rubric with a new search-strategy.md (four gh search issues queries tied to my fit profile -- Python/JS, web APIs, security tooling) and ranking filters that drop assigned issues, stale repos, and issue-farm-style repos with excessive generic labels. My first manual test queries returned mostly noise (beginner-practice repos, templated auto-generated issues), so I added an "api" keyword and an issue-farm label-count filter before trusting the strategy to a real scan. My first real scan caught a genuine rubric gap: it accepted an issue whose timeline referenced a commit saying "closes #103," even though my "Nobody already on it" check only looked at assignees and linked PRs -- I fixed the check to also flag closing-keyword commit references. When I used the scout to grade two issues I'd claimed on the Issue Selection site (both in Altinn/altinn-studio), it correctly rejected a third candidate for an already-open competing PR, and ranked my eventual pick as the stronger, more reproducible bug fix of the two it accepted.

Unit 6: Did not build or use a voice-guard tool this week.

I did not get to this unit's tool work. I spent my available time attempting to set up the Altinn/altinn-studio project locally instead, and did not reach the voice-guard step. Nothing to report as broken, since nothing was attempted.

Unit 7: Did not build or use a ship-gate tool this week.

I did not get to this unit's tool work for the same reason as Unit 6 -- I was still stuck on environment setup for my claimed issue and did not reach this stage of the toolkit.

Unit 8: Did not build or use a PR-monitor tool this week.

I did not get to this unit's tool work. I was unable to progress past local environment setup on my claimed issue, so there was no draft PR for a monitor tool to act on.

## Why I Chose This Issue

I used issue-scout to search for candidates matching my fit profile (Python/JavaScript, web APIs, security tooling, system design). My scan on 2026-11-11 returned mostly noise from issue-farm repos, so I tightened my queries before trusting a real scan. I then went to the AI301 Issue Selection site and claimed two issues in Altinn/altinn-studio, and graded both directly with issue-scout. My scout accepted this issue (#12123) and a second candidate, and rejected a third for an already-open competing PR; it ranked #12123 slightly higher as the more reproducible bug fix of the two. The issue itself is a small, well-scoped frontend layout bug: a UI element shifts position ("bounces") when a user adds a second text entry, because the row holding the app's name has no placeholder reserved for a delete-button column that only appears once a second entry exists.

Reading the issue thread more closely after claiming it, I noticed another contributor had asked to work on this back in June 2024, and the maintainer had approved it in September 2024 -- but no pull request ever followed, over a year later. Per my own rubric's logic from issue-select (an unaddressed claim counts as active only within roughly 60 days), this is a lapsed claim, not a live one, so I judged it still open to work on. My scout's rubric didn't explicitly check for a claim this old on a specific issue during this grading run, which is a real gap worth noting -- it flags assignees and open PRs, but an informal "I'll work on it" comment from over a year ago with no follow-up isn't something it weighs on its own; I had to read the thread myself to make that call.

Claim comment: claim pending, as of 2026-11-29. I held the issue via the Issue Selection site's Claim feature, but did not post a formal claim comment on the GitHub issue itself before running out of time to proceed further.

**Toolkit**

- Tool: issue-scout (my search strategy and rubric)
- What it produced: an accept verdict on this issue, ranking it above one other accepted candidate and correctly rejecting a third for an open competing PR
- Difficulties: the rubric didn't explicitly weigh an old, stale "I'll work on it" comment from 2024 on this specific issue -- I had to read the thread manually to judge it lapsed
- What changed: nothing yet; this is a real gap I'd want to close by adding an explicit check for stale informal claim comments with a maintainer's go-ahead, not just assignees and open PRs

## Understanding the Issue

### Problem Description

In the Altinn Studio text editor, the row for an app's built-in `appName` text entry has no delete button, because `appName` itself can't be deleted. When a user adds a second, deletable text entry, a new column appears to hold that entry's delete button -- but since the `appName` row has no equivalent placeholder reserved in that column, the whole row shifts ("bounces") once the new column appears.

### Expected Behavior

Adding a new text entry should not shift or visually disturb the existing `appName` row; the layout should stay stable because a placeholder (an empty element) already reserves the delete-button column's space for `appName`, even though no actual button renders there.

### Current Behavior

The `appName` row visibly bounces/shifts the moment a second text entry is added, because its row only gains that extra column's space reactively, with nothing reserved for it beforehand.

### Affected Components

Based on the issue description, this is in Altinn Studio's text-editor UI component, specifically the table/list rendering of text entries and their associated delete-button cells.

**Toolkit**

- Tool: issue-scout (reading the real issue thread, not an automated step)
- What it produced: a written-out understanding of the actual bug, which the scout's rubric doesn't itself extract -- the rubric judges whether an issue is worth taking, not what it says
- Difficulties: none met for this section
- What changed: nothing

## Reproduction Process

### Environment Setup

I cloned Altinn/altinn-studio locally. The project's setup instructions required Docker, which I did not have working correctly on my machine. When I tried to proceed anyway, I hit an error I didn't understand how to resolve, and I was not able to get the project running locally in the time I had. I did not reach the point of reproducing the bug itself.

### Steps to Reproduce

I was not able to get far enough to run the project and attempt these steps.

### Reproduction Evidence

- Commit showing reproduction: none -- I did not reach a working local environment.
- Screenshots/logs: none.
- My findings: I was unable to reproduce the issue because I did not successfully stand up the project locally. The issue itself includes the original reporter's own screen recording showing the bug, which I reviewed, but I have not independently confirmed it myself.

**Toolkit**

- Tool: none used for this phase
- What it produced: n/a
- Difficulties: setting up Altinn/altinn-studio's local environment, which I did not complete
- What changed: nothing; I would want more time, or a smaller first issue, to get past this step next time

## Solution Approach

I did not reach this stage. I was unable to set up the project locally and reproduce the issue, so I have not analyzed the root cause in the actual codebase, and have not written an implementation plan.

**Toolkit**

- Tool: none used for this phase
- What it produced: n/a
- Difficulties: n/a -- did not reach this stage
- What changed: nothing

## Testing Strategy

I did not reach this stage, since I did not successfully reproduce the issue or write a fix.

**Toolkit**

- Tool: none used for this phase
- What it produced: n/a
- Difficulties: n/a -- did not reach this stage
- What changed: nothing

## Implementation Notes

2026-11-11: Claimed issue #12123 on the Issue Selection site after grading it with issue-scout, which accepted it and ranked it above one other candidate.

2026-11-29: Realized I had not progressed past claiming the issue. Attempted to set up Altinn/altinn-studio locally but did not get a working environment in time to reproduce the bug, write a plan, or open a PR.

**Toolkit**

- Tool: none used for this phase
- What it produced: n/a
- Difficulties: n/a
- What changed: nothing

## Pull Request

PR Link: none opened.

PR Description: n/a -- no PR was opened.

Maintainer Feedback:
- none yet

Status: Not started. I did not progress past local environment setup for this issue.

**Toolkit**

- Tool: none used for this phase
- What it produced: n/a
- Difficulties: n/a
- What changed: nothing

## Learnings and Reflections

### Technical Skills Gained

I practiced using issue-scout -- a search-and-rank tool I built on top of my Unit 1 rubric -- to evaluate real, unfamiliar GitHub issues rather than practice eval packages, including judging a stale, informal claim comment that my rubric itself didn't explicitly check for.

### Challenges Overcome

I was not able to overcome the core challenge of this unit: standing up a real, large production codebase (Altinn Studio, a Norwegian government platform) locally in the time I had. I underestimated how much setup time a project of this size would need compared to the smaller practice repos I'd worked with in Units 1-4.

### What I'd Do Differently Next Time

I would pick a smaller, simpler project for a first real contribution, and budget real time for environment setup before assuming I could reproduce and fix an issue in one sitting. I'd also extend my issue-scout rubric to explicitly flag a project's apparent setup complexity (number of services, a Docker-based dev environment, length of the CONTRIBUTING guide) as a factor, not just whether an issue itself is well-scoped.

### Resources Used

- The issue thread itself (https://github.com/Altinn/altinn-studio/issues/12123), including the original reporter's screen recording, which showed me what the bug actually looks like even though I could not reproduce it myself.
