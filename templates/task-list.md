# Task list

I fill this in before I start Claude Code. First I ask the customer, then I write down the answers. What I do not know goes under "Still open". Claude must ask me about it and must not guess.

## Questions for the customer

- What goes wrong today?
- What should be better afterwards, and how will you notice it?
- Who uses it, and who may see and do what?
- Which prices, limits, times and deadlines apply?
- Which personal data is really needed, and for how long?
- How much data may be lost at most in an emergency: one hour or one day?
- What happens if something goes wrong or somebody is late?
- What do you need first, and what can wait?

## The list

```text
TASK: [Name of the project]

PROBLEM
[What goes wrong today?]

GOAL
[One sentence: what should it do, and for whom?]
It is done when: [How will I know that it is good?]

SIZE
- Users: [how many people, which departments or branches]
- Used at the same time by about: [number]
- Main parts: [e.g. vacation, payroll, time tracking]
- Sensitive data: [e.g. salaries, health data, none]
- Data we may lose at most in an emergency: [e.g. one hour, one day]

LANGUAGE AND DEVICES
- App language: [e.g. German] / Code and files: English
- Devices: [phone, tablet, computer]

VERSION 1
- [What must work first?]

RULES
- [Prices, limits, opening hours, deadlines]

USERS AND ROLES
- [Who may do and see what? Who creates the accounts?]

WHAT IF
- [Mistakes and special cases: too late, wrong click, forgotten password]

DO NOT BUILD
- [What is not part of it?]

STILL OPEN, ASK ME
- [What I do not know yet]

EXAMPLE CASES
1. [Input]: [expected result]
```

## Good example cases

An example case says: this goes in, this must come out. Claude turns the cases into tests. Without them, the AI decides alone what is right.

I use real numbers, and I work out the result myself before I ask the AI. I want at least one case of each kind:

| Kind | Question |
| --- | --- |
| Normal | What happens on an ordinary day? |
| Limit | What happens exactly where a rule changes? |
| Special | What is rare, but does happen? |
| Forbidden | What may somebody not do or not see? |
| Wrong input | What happens if somebody makes a typing mistake? |
