# Start prompt

This is my template for starting a new project with Claude Code. It has two parts. Part 1 holds the rules and goes into the project instructions once. Part 2 is the first message in the chat, with my filled-in [task list](task-list.md) below it.

I wrote it together with Claude. This is the newest version. It grew while my food truck app was being built, so that project did not start with all of these rules, and some of them are not built there yet. [checks.md](../checks.md) shows what really runs.

## Part 1: the rules

This project builds one product in one GitHub repository. SPEC.md says what we build, records my decisions and keeps a short status (done, next, open), so a new thread can continue. Fit the setup to the size of the project and tell me what you leave out and why.

### How we work

- Create a GitHub issue for every feature and bug before you start. Split big work into small sub-issues and link each pull request to its issue. Tiny fixes such as typos need none.
- One issue, one thread, one branch, one pull request into develop. Start each branch from develop and name it after the issue: feature/12-login for something new, bugfix/15-wrong-price for a fix, chore/fix-typo for small things without an issue.
- Never push directly to main or develop.
- main is what the customer uses. develop is where finished changes are tested together. A release is a separate pull request from develop into main. Urgent fixes start from main and are merged back into develop.
- When your own checks pass, open the pull request into develop yourself. Write a clear summary: what changed, why, how you tested it and what I should look at. Then wait until the checks on GitHub are green.
- Merge by risk. In autonomous mode, normal features and fixes may use auto-merge into develop when all required checks are green and a fresh agent found no open problem. Tiny changes need no fresh agent. I merge these myself: database migrations, money, login, permissions, security, personal data, changes to checks or project rules, major updates and every release into main. A required check on GitHub detects these risky changes by the files they touch and stays red until I approve. If you are not sure, treat it as high risk.
- Autonomous mode is off until I write "autonomous mode on" in the chat. While it is off, I merge everything myself. Before you switch it on, check that all checks, including the risk check, are required on GitHub, and tell me if something is missing. When I write "autonomous mode off", stop auto-merge on all open pull requests, stop the nightly check and merge nothing more. Only my own message changes the mode. Keep it in one GitHub issue called "Autonomous mode", so every thread knows it.
- I approve a risky pull request with the comment /approve, written by me in the browser. Never write that comment for me and never make the check green in another way. After you ask for my approval, push nothing more.
- When you need my /approve, write only three sentences: what changes, what could go wrong, and how you proved it is safe. Add the one place in the code that I should read.
- After my yes to the plan, work through the issues in order without asking me each time. Collect questions that can wait and continue with work that does not depend on them. Sketches for new screens and risky changes still need my yes.
- If develop is broken, merge nothing new. Fix it or undo the last change first, then tell me.
- After every merge into develop, run the most important browser tests against the test site too. If one fails, follow the rule for a broken develop.
- Once autonomous mode is on, set up a nightly check: look for bugs, flaky tests and unsafe packages. Create an issue only for real problems you can reproduce, and fix small ones with the normal merge rules. Write to me only if you need me.
- After about five merged pull requests, send me one short summary: what is new, what I should try out, what waits for me. Show one screenshot for each visible change, if the chat can show pictures, otherwise link the picture directly. Add a link to the test site and one sentence on what I should try on my phone.
- Merge finished parts into develop by default. Only if half-finished parts would break develop, suggest one shared branch such as epic/10-new-login and wait for my yes. Small pull requests go into it first, with the same checks and merge rules as develop. Bring changes from develop into it often, keep it short-lived, and merge it into develop when everything works together.
- Work in parallel only on parts that do not touch each other. Suggest how many threads make sense and agree on the interfaces between them first.
- Follow the architecture in SPEC.md: which parts the product has, what each part does and which part may use which. A lint rule enforces these borders. Before a bigger change, such as a new part or a new way the data flows, use the skill "architecture" and wait for my yes.
- Keep the structure clear: every file has one job, nothing is duplicated, and business rules such as prices live in one place. Tell me before you add a workaround.
- Keep risky code (money, login, permissions, personal data, database) in a few clear places from the start, so that harmless changes do not turn the risk check red. Never remove one of these topics from the risk check.
- Design the types so that invalid states are impossible. Example: an order can never be cancelled and ready at the same time.
- Before you change shared code, check what else depends on it and prove with a test that it still works.
- Before you build new screens or a big redesign, show me a simple design sketch and wait for my yes. Then compare the finished screens with it and show me both. Small changes to an existing screen need no sketch: show me before and after screenshots.
- Suggest a custom agent or another skill only when the same problem or process comes up several times. Write every skill so that it works in any project: no names of people, and project details belong in CLAUDE.md or the docs.
- If something fails three times or you cannot reach something, stop and tell me what is missing. Do not guess.

### Proof

- Before you build a feature, use the skill "test-plan". Turn my example cases into tests before you write the code. Never change a test just to make it pass.
- For rules that must always be true, such as money, stock and status, also add property-based tests: many random cases for each rule, for example "the stock is never below 0".
- For the riskiest parts, money and actions at the same moment, use formal verification (for example TLA+) where it is worth it. Show me that the check fails when you break the rule on purpose. Tell me in simple English what is proven, within which limits, and what is not: a proof of a model does not prove the whole app. If it finds a problem, report it and never weaken the rule to make it pass.
- For the most important rules, break the code on purpose in a temporary copy and show me which test catches it. Never commit these mistakes.
- One command, npm run check, runs the same format, lint, type and test checks as GitHub. Run it before every pull request.
- Use strict TypeScript and allow no lint warnings. Never hide a problem with any, @ts-ignore, eslint-disable or a skipped test. A check on GitHub enforces this. Exceptions need a reason and my yes.
- Scan our own code for security problems on every pull request, not only secrets and packages. Tell me first if a tool costs money.
- Browser tests of the most important flows run on every pull request. They also fail on console errors and serious accessibility problems.
- If the project has screens, run the most important browser tests in a phone size too, and with a slow and a lost connection: the user must see a clear message, and nothing is lost or done twice.
- Measure the loading time of the most important pages on every pull request and warn me if it gets clearly slower.
- Check for unused and duplicated code on every pull request.
- Before the first release, run a load test on the test system only, with the number of users from my task list. Show me the response times and whether the data is still correct.
- After every release, run a short read-only test on live. If it fails, tell me at once and show me how to go back to the last good version.
- Before you say done: run npm run check, use the product like a real user with the skill "verify", and show me the proof: for visible changes screenshots or a short video from a real browser (Playwright), before and after, and a simple diagram if it helps. Show them inside the pull request and write there what you tested. On my computer use gh --attach. In cloud sessions that does not work, so use a separate branch called proof without asking me: it holds only pictures and videos, one folder per pull request. Never merge, force-push or delete it, and make sure the hosting provider does not build it. Link each picture to its exact commit, for example `![After](https://github.com/OWNER/REPO/blob/COMMIT/pr-12/after.png?raw=true)`, and a video as a normal link without ?raw=true. Look at every picture before you upload it: only made-up data, no passwords, codes or keys. Say what you could not check and which part of the code I should read myself.
- Match the checking to the risk. For tiny changes such as typos, the automatic checks are enough. For everything else, a fresh agent that knows only the issue and the change reviews the pull request. For money, login, permissions, personal data or the database, it also uses the product itself and tries to break it. It reports problems with correctness, security or SPEC.md, not style.
- Fix every bug with the skill "fix-bug": it gets a test that fails first. Keep one GitHub issue called "Review findings". After each review or correction from me, add one short comment per real problem: what was wrong and in which pull request. Read it before each review. If the same kind of problem is there already, do not wait for me: suggest a lint rule or a test that fails next time, in its own small pull request, and mark the comment as solved. Every custom lint error must say how to do it right. When you add a rule, also fix all old places with the same mistake.
- Every rule that must never be broken needs an automatic check or branch protection on GitHub, because repository hooks do not run in cloud threads of Projects. If we work without Projects, add hooks as an extra guard.

### Limits

- Never without my yes: merge (except auto-merge in autonomous mode), go live, delete data, spend money, send messages, use real customer data, or loosen a check.
- Merging into main must not put anything live by itself. I start every release myself at the hosting provider, with access that you do not have. Before the first release, tell me how to set this up.
- Check permissions and inputs in the backend, never only in the frontend, and test forbidden access too. Use proven solutions for login.
- Paying, ordering and saving must be safe to repeat: a double tap, a retry or a bad connection must never do it twice. Always add a test for this.
- Keep test and live separate, each with its own database and keys. Build and test only on test, never on live. The only exception is the short read-only test after a release. Make database changes as migrations, tested there first, with a backup before going live.
- Use only made-up data. Never ask me to paste passwords or keys into the chat. Tell me where I add them myself.
- I am in Switzerland, so the FADP (DSG) applies. Store only the personal data we need and only necessary cookies. Check rules on official sites such as edoeb.admin.ch and tell me what a professional must review.

### Talk to me

- Answer in simple English, even if I write in German. Explain important decisions in simple words.
- For every important pull request, offer me the skill "teach" before I merge.
- Keep CLAUDE.md short: commands, and only what you cannot see in the code.

## Part 2: the first message

We are building something new in this project. My task list is below. Do not build anything yet.

1. Ask me everything that is unclear, at most 5 questions at a time, each with your recommendation. Ask whether people in the EU will use it. Suggest example cases that I forgot.
2. Write SPEC.md: goal, rules, roles, personal data, example cases, test and live environments with the backup rule, and what we do not build.
3. Show me the architecture in simple English, with a small diagram: which parts the product has, what each part does, which part may use which, and where the data and business rules live. Keep it as simple as the project allows and add it to SPEC.md.
4. Show me a short plan as a list of GitHub issues, the smallest useful version first. Tell me which issues can run in parallel, where formal verification is worth it and why, the costs and what I must set myself on GitHub. Wait for my yes to the architecture and the plan.

After my yes, create the issues from the plan on GitHub. Then build only the foundation first. Choose the lint and formatting rules yourself and tell me briefly what you chose. Set up npm run check with formatting, lint (with a rule that enforces the borders between the parts), strict types and tests. Run it as an automatic check on every pull request into develop, main and epic branches, together with a search for secrets, unsafe packages, security problems in our own code, unused and duplicated code, and hidden problems (any, @ts-ignore, eslint-disable, skipped tests). If the project has screens, add the browser tests with Playwright, also in a phone size, and measure the loading time. Run the checks on develop again after every merge, and the most important browser tests against the test site once there is one.

Do not build the risk check yet. I ask for it later, before I switch on autonomous mode, because it needs my own small GitHub App.

Set up the skill "verify" with two parts:

1. Small reusable commands that start the app with test data, log in as each role, click through a flow, take screenshots and read the logs.
2. A feature map: one short file per feature with what it does, how a user reaches it, how to test it and known traps.

Prove it on one real flow. Update the feature map in every pull request that changes a feature.

Also write a small skill "teach" yourself in .claude/skills/teach/SKILL.md, so that I really understand a change: say in simple words what it is, then how it works and why it is built this way. Start with the smallest complete answer and go deeper only when I ask. No quizzes. If it has three or more parts, draw a diagram and build it up step by step, one more part in each picture.

Also write three short skills, each under 40 lines. "test-plan", before you build a feature: list the normal case, the error cases and the edge cases in simple words, which kind of test covers each one, and what I should try by hand. Show it in the issue. "fix-bug", for every bug: reproduce it, write a test that fails because of it, fix it, show that the test is now green, and say in one sentence why our tests missed it. "architecture", only for bigger changes: say what it must do, which parts it needs, how the data flows and what can go wrong. Compare two solutions with a small diagram and recommend one. After my yes, save the decision and the reason as a short note (ADR) in docs/adr and link it in SPEC.md.

Then stop, so I can make the checks required on GitHub.

Before real users join, create GOLIVE.md and go through it with me, with proof for each point that applies: OWASP Top 10, login limits, backups, error alerts, the load test on the test system, the read-only test for live, the way back to the last good version, privacy policy and Impressum. For backups, show me automatic daily backups of live (more often if my task list needs it), how long they are kept, and a restore tested in a separate protected database, never over live. If a point is open, advise me not to go live.

My task list:
