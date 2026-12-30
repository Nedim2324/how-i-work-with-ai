# Checks: what runs automatically and what I approve

This is the state of my food truck app on 30 December 2026. The app is not finished, and its repository is private.

## Runs on every pull request

Claude built these checks with GitHub Actions. I made them required in the GitHub settings, so GitHub blocks the merge until all of them are green:

| Check | What it finds |
| --- | --- |
| Formatting, lint and types | Untidy code, wrong types, and comments that switch a check off |
| Tests | Broken rules. They include my example cases and tests with many random cases for stock, order status and payment |
| Browser tests | Broken screens, on a phone size and a tablet size. They also fail on browser errors and serious accessibility problems |
| Many guests at once | Mistakes when many people order at the same moment, on a real test database |
| Model of payment and orders | Orders of events that would break a payment rule. It tries every order of events in a small model (TLA+). This proves the model, not the whole app |
| Security scan | Security mistakes in our own code |
| Secrets and packages | Keys or passwords in the code and its history, and packages with known serious security holes |
| Risk check | Changes to risky files. It stays red until I approve |

## Why there are no hooks

Hooks are small programs that start by themselves while Claude works, for example to block a command. This project has none. Claude works in cloud threads, and hooks from the repository do not run there. So the required checks on GitHub do this job: Claude cannot merge anything while a check is red.

## What I approve

If a pull request changes anything outside a short list of harmless files, the risk check stays red. I look at the change and write `/approve` on GitHub. A new commit makes it red again.

We tested this with a pull request that was never meant to be merged: my comment turned it green, and the next commit turned it red again.

The risk check protects against accidents. It does not stop somebody who wants to get around it on purpose.

## What Claude may merge alone

I merged every pull request myself until 30 December 2026. That evening I switched on what I call autonomous mode, and I can switch it off at any time. Now Claude may merge a change alone if all of this is true:

- all required checks are green
- the risk check is green without my approval
- a fresh AI agent found no open problem in the newest version (a typo needs no agent)

This mode is new, so I cannot say yet how well it works.

These changes always stay with me, even if the risk check misses one:

- database, money and login
- permissions, security and personal data
- changes to the checks or the project rules
- major updates of packages
- every release

## Before the pull request

- Claude uses the app in a real browser and shows me screenshots, or a video if there are several steps.
- For bigger changes, a fresh AI agent reviews the work. Real problems are collected in one list, which is read before the next review.

## What is missing

- No AI agent runs inside the automatic checks on GitHub. Claude starts the reviews.
- Test coverage is not measured.
- Loading time, slow internet and duplicated code are not checked yet.
- There was no release yet, so the steps for a release are not tested.
