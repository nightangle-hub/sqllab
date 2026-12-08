# SQL Lab beginner readability pass

Status: implemented on a review branch based on PR #5. Not merged or deployed.

## Review decision

The earlier proposal was too broad for the requested experience. It suggested several instructional sections and a separate path, which could make the screen busier. This pass keeps one exercise, one screen, and adds only the guidance needed to start.

## Changes

- Reword task labels in plain language: “Your goal”, “Show these details”, “Put rows in this order”, and “Also do this”.
- Translate ascending/descending into directions such as “smallest to largest” and “oldest to newest”.
- Rewrite the opening five exercises in everyday language, with starter queries that let the learner change one part at a time.
- Put one first-step hint directly under the task so the learner can begin without searching through the Coach.
- Rename help controls to make their purpose clear before a learner has tried a query.
- Use “Check my answer” for the main action and say to change one part at a time.

The exercise sequence, stable IDs, SQL grading, saved progress, and one-exercise screen remain intact. No new dashboard, mode switch, or multi-panel walkthrough is added.

## Verification

The build, JavaScript syntax checks, curriculum embedding, sort wording checks, and SQLite parsing of the five opening starter and answer queries passed locally. Playwright browsers could not be downloaded in this workspace (the browser host returned HTTP 403), so the Chromium/WebKit suites have not yet been rerun against these changes. A GitHub Actions workflow is configured to run the existing full and responsive suites on this branch and pull requests to main. No run has been reported yet.

The current automated suites measure technical behavior, not whether a learner can explain a question. A beginner comprehension check on the first five exercises is still needed.

PR #5's physical iPhone Safari, real keyboard, VoiceOver, and Add to Home Screen checks remain separate release checks. GitHub Pages was not configured on main when reviewed.
