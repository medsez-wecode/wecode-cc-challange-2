# Break It, Fix It

> WeCode Coding Club Project 5 · Security

**Status: idea.** The team has not started yet. This page explains the idea. We will decide the details together. The app will be added to this repository when we start.

## The idea

We get a small web app with security holes in it **on purpose**: a club notice board where members log in, write posts and add comments. It is written in Python (Flask) and uses an SQLite database.

The app has 5 security holes. We don't say which ones: finding them is part of the work.

For each hole we:

1. Find it, like an attacker would
2. Prove it with a test that fails
3. Fix the code
4. Show that the same test now passes

## Rules

- We only attack **our own app, on our own computer**.
- Never try these things on a real website or on someone else's system. Attacking a system without permission is a crime.

## The plan: 4 sessions

Each session is about 2 hours.

| Session | Goal |
|---|---|
| 1 | Run the app and look at it like an attacker: who would attack it, what would they want, and how? |
| 2 | Find the holes and prove each one with a failing test (pytest) |
| 3 | Fix the code until all tests pass |
| 4 | Add security scanners to GitHub Actions, then write a short security report and present it |

## What you will learn

- **Code:** secure coding basics, the most common web attacks (OWASP Top 10), security tests, security scanners
- **Beyond code:** thinking like an attacker, the ethics of security work, explaining a risk to people who don't write code

## Tools

Python, Flask, SQLite, pytest, pip-audit and gitleaks. Everything is free and runs on your own computer.

## How we will work

Like in [Project 1](https://github.com/medsez-wecode/wecode-cc-project1-vocab-memorizer): one milestone per session, small issues and one pull request per issue. We will add these when the project starts.
