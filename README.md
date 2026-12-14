# Break It, Fix It

> WeCode Coding Club · Challenge #2 · Security

## The story

The club has a small notice board app: members log in, write posts and add comments. It works. But it has **5 security holes**, put there on purpose. We don't say which ones: finding them is your job.

The app is written in Python (Flask) and uses an SQLite database. We will add it to this repository when the challenge opens.

## Your mission

For each hole you find:

1. **Find it** like an attacker would. What could a bad user do?
2. **Prove it** with a test that fails (pytest).
3. **Fix** the code.
4. **Show** that the same test now passes and that the app still works.

## Rules

- This is a **solo** challenge. You work alone, in your own fork of this repository.
- Attack **only your own copy of the app, on your own computer**.
- Never try these things on a real website or on someone else's system. Attacking a system without permission is a crime.
- **Fair play:** read other people's answer issues only after you have posted yours.

## What you hand in

[Open your answer issue](https://github.com/medsez-wecode/wecode-cc-challange-2/issues/new?template=answer.yml) with a link to your fork and one part for each hole:

- **What:** what can an attacker do? Write it so that someone who doesn't write code understands the risk.
- **Proof:** the name of your test.
- **Fix:** what you changed, and why it works.

At the review, you show one attack and its fix live, and explain them.

**Level up (optional):** add the security scanners pip-audit and gitleaks to a GitHub Actions workflow in your fork.

## What you will learn

- **Code:** secure coding basics, the most common web attacks (OWASP Top 10), security tests, security scanners
- **Beyond code:** thinking like an attacker, the ethics of security work, explaining a risk to people who don't write code

## Tools

Python, Flask, SQLite and pytest. Everything is free and runs on your own computer.
