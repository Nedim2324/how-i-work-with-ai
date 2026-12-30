---
name: test-plan
description: Write down what to test before a feature is built. Use before you write code for a new feature or a changed rule. Not for typos or changes that only touch the look.
---

# Plan the tests

The plan comes before the code. It says how we will know that the feature works. Do not write any code yet.

1. Read the issue, the rules and the example cases. If a rule is missing or unclear, ask. Do not guess.
2. If I have written test cases already, start with mine. Say which ones are missing.
3. List the cases in simple words. For each one, write what goes in and what must come out:
   - **Normal:** what happens on an ordinary day?
   - **Error:** what if the input is wrong, the connection is lost or another service does not answer?
   - **Edge:** what happens exactly at a limit, at the same moment, or twice?
   - **Forbidden:** what may somebody not do or not see?
4. Choose the cheapest kind of test that can really find the mistake:
   - **Unit test:** one rule or one calculation
   - **Integration test:** several parts together, for example the server and the database
   - **Browser test:** what a user sees and taps
5. Put the cases with the biggest damage first, for example money, login and personal data.
6. Add one or two things that I should try by hand on my phone.
7. Say what the plan does not cover, and why.

Write the plan into the issue as a short table: case, expected result, kind of test. Leave out cases that check the same thing twice.
