---
name: architecture
description: Plan how a bigger change is built, before any code is written. Use for a new part of the product, a new outside service, a new way to store data, or a change to how the parts work together. Not for small features, bugs, texts or colors.
---

# Plan the architecture

The goal is that I can decide how it is built and explain why. Do not write any code yet.

1. **What must it do?** Say it in two or three sentences. Add what it must handle, for example how many users at once or a bad connection. If something is unclear, ask.
2. **Which parts does it need?** Give each part one job, and say which part may use which. Use the parts that exist before you add a new one.
3. **Which way does the data go?** Follow one real example from the first tap to the result. Say where the data is stored and which part decides.
4. **What can go wrong?** Look at a lost connection, two people at the same moment, the same request twice, a service that does not answer, and somebody without permission.
5. **Compare two solutions.** One of them is the simplest that could work. For each, say what is good, what is bad, what it costs, and how hard it is to change later. Recommend one and say why.

Draw the recommended solution as a small diagram with at most six parts. Use simple English and explain each technical word once.

Then stop and wait for my decision.

## After my decision

Write a short note, called an ADR (Architecture Decision Record). Put it where the project keeps its decisions:

- **Problem:** what we had to solve
- **Decision:** what we chose
- **Why:** the reason, and the solution we did not choose
- **Consequences:** what gets easier, what gets harder, and when we should think about it again

Never rewrite an old note when a decision changes. Write a new one and link the two.
