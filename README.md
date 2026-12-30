# How I work with AI

I'm Nedim. I build software with Claude Code, an AI that writes code. This repository shows how I give it work, how I check the result, and what I decide myself.

My practice project is an ordering app for a food truck festival. The customer is made up, there is no real money, and the app is not finished. Its code is private, so I describe the work here.

![Three screens of the food truck app on a phone: the menu, one dish and the order](images/app-screens.png)

## My workflow

```mermaid
flowchart LR
    ask["1. Ask"] --> plan["2. Plan"] --> build["3. Build"] --> prove["4. Prove"] --> approve["5. Approve"]
    prove -- "a check is red" --> build
    approve -- "I find a problem" --> build
```

1. **Ask.** I ask the customer what goes wrong today and fill in my [task list](templates/task-list.md). Claude asks me about everything that is unclear.
2. **Plan.** Claude writes down the rules, the example cases and a plan. It builds nothing before I say yes.
3. **Build.** Every feature or bug gets an issue, a branch and a pull request. Example cases become tests before the code is written.
4. **Prove.** "Done" is not enough. The [automatic checks](checks.md) must be green: lint, types, tests, browser tests and security scans. Claude also shows me what it saw in a real browser.
5. **Approve.** I read the summary, look at the proof and decide. Risky changes stay blocked until I approve them. Claude may merge small harmless changes alone, but only when every check is green.

## What is in here

| File | What it shows |
| --- | --- |
| [Task list](templates/task-list.md) | What I find out before I start |
| [Start prompt](templates/start-prompt.md) | The rules I give Claude |
| [Checks](checks.md) | What runs automatically, what I approve, and what is still missing |
| [Skills](#skills) | Instructions that Claude uses again and again |
| [Example](example-bug.md) | A real bug, from finding it to the fix |

## Skills

A skill is a text file with instructions. Claude reads it when a certain kind of task comes up, so I do not have to explain the task again. My food truck app has two:

| Skill | When | What Claude does |
| --- | --- | --- |
| [verify](skills/verify/SKILL.md) | Before a change counts as done | Uses the app like a real user, tries to break it, and shows screenshots as proof |
| [teach](skills/teach/SKILL.md) | Before I merge something important, if I want it | Explains the change in simple words, so I know what I approve |

Three more are new. They are not in my app yet, so I cannot say how well they work:

| Skill | When | What Claude does |
| --- | --- | --- |
| [architecture](skills/architecture/SKILL.md) | Before a bigger change | Compares two solutions, draws the better one, and writes down why I chose it |
| [test-plan](skills/test-plan/SKILL.md) | Before a feature is built | Lists what to test, which kind of test fits, and what I should try by hand |
| [fix-bug](skills/fix-bug/SKILL.md) | For every bug | Reproduces the bug, writes a test that fails, and only then fixes it |

Claude wrote all five skills. They are general versions, without the details of my app, so anybody can use them.

## Who did what

**Me**

- I asked the customer, who was played by Claude, and decided the rules.
- Some ideas are mine. For example: reserve the money first and charge it later, beep more than once when the food is ready, and show the 20-minute pickup rule in large text before paying.
- I turned down designs until the result was right.
- I tested on my phone and set up the required checks on GitHub.
- I merged every pull request myself until 30 December 2026. That evening I allowed Claude to merge harmless changes alone. I still approve and merge everything risky.

**Claude**

- It wrote all of the app's code, the automatic tests, the database, the checks and the skills (saved instructions for tasks that come back).
- It wrote the issues, the pull requests and the project documents.
- It made many suggestions that I accepted.
- It wrote the texts in this repository, and I approved them.

I can read simple TypeScript, and I am still learning to write it myself.

## Ideas from others

- **Boris Cherny**, who created Claude Code: [let the AI check its own work](https://www.infoq.com/news/2026/01/claude-code-creator-workflow), and agree on a plan first.
- **Lauren Tan**: let tools and agents check as much as possible before a person has to. My skill "teach", which explains a change to me in simple words, is inspired by [Lauren Tan's skill](https://github.com/cursor/plugins/blob/main/pstack/skills/teach/SKILL.md).
- **Anthropic**: [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices). For example: let the AI interview you, then write down the plan.
