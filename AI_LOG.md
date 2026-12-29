# AI log

This file is part of your submission from week 5. Add one entry for each time AI helped you in a way that mattered: it wrote code you kept, it explained something you were stuck on, or it gave you an answer that turned out to be wrong.

Your teacher grades this log for honesty and for what you noticed, not for its length. "AI wrote this and I fixed two bugs" is a good entry. If you didn't use AI for a week's work, write that under the week's heading.

Copy the five lines below for each entry, and fill them in.

## Week 5

Entry 1 is required this week. Step 8 of the handout tells you what to do.

### Entry 1: two solutions, compared

- **The prompt (or a summary of it):** I asked AI for two different solutions for `sortEntries` (TODO 4), and for each one how its number of steps grows from 10 to 100 to 1,000 entries, and whether it changes the list it was given.
- **What the AI produced:** Solution 1 copies the list with `[...entries]`, then uses a `switch` on the order and `copy.sort(...)` with `compareTo`. AI said it is O(n log n). Solution 2 also copies the list, but sorts the copy with a bubble sort I can see: a loop inside a loop that compares neighbours and swaps them. AI said it is O(n²).
- **What was wrong or missing, and how I found it:** Nothing was wrong. I put each solution in `entry_queries.dart` in turn, saved, and ran `flutter test test/entry_queries_test.dart`. Both gave `+7: All tests passed!`. Both sort a copy, so the given list stays as it is, and the test "Sorting gives a new list and leaves the given list alone" passed for both.
- **What I changed:** I kept Solution 1 and removed Solution 2, because it grows more slowly when the list gets bigger, and it is shorter and easier for me to explain. I did not change Solution 1.
- **One thing I learned:** `sort` changes the list it is called on, so I must sort a copy. I also learned that two solutions can both be correct but one can be much slower: a loop inside a loop is O(n²).


## Week 6

Entry 1 is required this week. Steps 6 and 7 of the handout tell you what to do.

### Entry 1: a model class from JSON, checked with a test

- **Prompt to AI (paste it or summarize):** I asked AI to write Weather.fromJson from the TODO 1 comment.
- **What it produced:** Three lines that read current and current_units and return a Weather.
- **What was wrong or surprising:** Nothing was wrong. My own test with the real Lahore response passed.
- **What I changed and why:** I only formatted the code and wrote my own test.
- **What I learned:** Temperature can come as 20 or 19.9, so as num and toDouble handles both.
