---
name: fix-bug
description: Fix a bug so that it cannot come back unnoticed. Use for every bug, before you change any code.
---

# Fix a bug

Do not start with the fix. First prove that you understand the bug.

1. Write down what happens, what should happen, and the steps that lead to it. If something is missing, ask.
2. Reproduce the bug on the test system with made-up data. Never try things out on the live system. If you cannot reproduce it, stop and say what you tried. Do not guess.
3. Find the cause, not only the place where it shows. Look for the same mistake in other places.
4. Write a test that does what the user did. Run it and see it fail because of the bug, not for another reason.
5. Fix the cause with the smallest change that works. Never change a test just to make it pass.
6. Run the new test again, then the other checks. All must be green.
7. Use the product like the user who found the bug, and look at the result.

Then report:

- the cause, in one sentence
- the new test: red before the fix, green after it
- why the older tests missed the bug, in one sentence
- what you could not check
