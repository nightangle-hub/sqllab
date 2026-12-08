# Beginner SQL learning path

Status: review proposal based on learner feedback. This branch is separate from PR #5. It does not change, merge, or deploy PR #5.

## Problem to solve

The owner avoids SQL Lab because the exercise questions are consistently hard to understand. The current suite proves that queries can be graded and that the page works in Chromium and WebKit. It does not prove that a beginner can understand the tasks or learn from them.

The default learning path should help a beginner understand the request before asking them to write a full query.

## Proposed first experience

1. Start with a short, worked example. Explain in ordinary language what information to return and where it comes from.
2. Show how that request maps to SQL, one piece at a time:
   - `SELECT` means which details to show.
   - `FROM` means which table to read.
   - `WHERE` means which rows to keep.
   - `ORDER BY` means how to arrange the rows.
3. Let the learner run or change a working example before asking them to build a whole query from a blank prompt.
4. Add one new idea at a time. Explain unfamiliar terms beside the task, in plain language.
5. Keep multi-part questions and advanced topics such as joins, CTEs, and window functions out of the beginner sequence until the learner has practiced the building blocks.
6. Fade the examples gradually. Keep hints available without requiring an incorrect attempt first.

The 60-exercise suite can remain available as the full practice library. The default beginner path should use a smaller, ordered set and should not force the learner through advanced exercises.

## Example rewrites for the opening path

These examples use the existing first concepts and avoid adding new SQL features.

### 1. Show account details

**Goal:** Show the ID and customer name for every account.

**Think about:** Which table contains account information? Which two details should appear in the answer?

**SQL idea:** `SELECT` chooses details. `FROM` names the table.

### 2. Show payment details

**Goal:** Show the ID and amount for every payment. Include payments with any status.

**Think about:** The task asks for all payment rows. Do not filter by status.

**SQL idea:** Select two columns from the payments table.

### 3. Show active accounts

**Goal:** Show the ID and customer name for accounts marked active.

**Think about:** Keep only rows where the account status says “active”. In the data, compare the status field with the word active.

**SQL idea:** `WHERE` keeps rows that match a condition. Text values go in single quotes.

### 4. Show payments of at least $1,000

**Goal:** Show the ID and amount for payments worth $1,000 or more. Include payments worth exactly $1,000.

**Think about:** “At least” includes the boundary value.

**SQL idea:** Use a number comparison that includes equality.

### 5. Show failed or pending payments

**Goal:** Show the ID and status for payments marked failed or pending.

**Think about:** A payment can match either status. It does not need to match both.

**SQL idea:** Use `IN` to check whether a value matches one item in a short list. Or teach the equivalent `OR` form first.

## Question format

Each task should use a consistent, low-clutter pattern:

- **Goal:** one plain-language sentence
- **Show:** the requested details, described as fields or columns
- **Keep:** any row filter, with unfamiliar terms explained
- **Order:** only when the order matters
- **One new idea:** a short explanation and tiny example
- **First step:** one concrete action, not a broad hint such as “inspect the data”

Avoid stacking multiple new ideas in one exercise. Split a multi-part task into smaller steps or make the extra requirements optional practice.

## Review gate

Before replacing the existing default path, have a beginner try the first few exercises without coaching. They should be able to:

- explain what the task wants in their own words;
- identify what information the result should show;
- know what to try first without guessing at SQL jargon;
- recover from a mistake using one clear hint.

A technically passing suite is not a substitute for this comprehension check. Keep the existing Chromium and WebKit results as evidence of technical correctness, and report beginner comprehension separately.
