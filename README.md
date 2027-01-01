![Darwin · AI evaluation](cover.png)

# Darwin

**Find out whether an AI-written change really makes your app better.** Give Darwin a goal and examples of correct behaviour. It tries changes, scores each one and shows you which is worth keeping.

![A Darwin report comparing cost, tokens and response time before and after a change](images/report.png)

*A report from the built-in demo, which uses made-up data.*

## Why it matters

An AI can write a convincing change in seconds. It can also fix three cases while quietly breaking four others. Darwin checks every case, so you decide from evidence instead of a good-looking diff.

## What it does

- **Starts from your goal,** such as lower cost, faster replies or more correct answers.
- **Tries several ideas side by side** and compares accuracy, cost and response time.
- **Rejects changes that break what already worked,** even when the overall score goes up.
- **Tests the winner again on separate examples** before suggesting it.
- **Never edits your original project.** You get a change to review and apply yourself.
- **Explains each decision** in a report you can open in the browser.

## Results

On the small example project included with Darwin:

| Correct answers | Before | After |
|---|---|---|
| Examples used while improving | 4 of 10 | **10 of 10** |
| Separate examples, kept aside | 3 of 8 | **8 of 8** |

## A question it can answer

> Can a voice assistant use a cheaper model for simple requests without misunderstanding more callers?

## Built with

Python and SQLite. It works with a local or hosted AI model.

---

[More projects](https://github.com/eatncodee) · Source code is private.
