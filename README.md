# Software Engineering Space

A beginner course in the basics of software engineering: **Python, APIs, databases and testing**.
Short cards. Simple words. Exercises that check your answer by themselves.

Banana the dog is your guide. Every card you finish gives Banana a treat.

## What is inside

| Part | Cards | You learn |
| --- | --- | --- |
| Start | 2 | Run code. Put Python on your computer. |
| Python | 8 | print, variables, lists, if/else, loops, functions, dictionaries, reading errors |
| APIs | 5 | Requests and responses, JSON, real APIs, keeping keys secret, building your own API with FastAPI |
| Databases | 3 | Tables, SQL with sqlite3, WHERE, UPDATE and safe `?` values |
| Testing | 4 | Bugs, `assert`, edge cases, pytest |
| Final check | 10 questions + 3 challenges | Everything mixed together |
| Home project | 6 steps | Banana's Treat Tracker, built on your own computer |

Every card has three parts:

- **Look**: the idea in a few short lines, plus code you can run and change.
- **Think**: one quick question. You see right away if your answer is right.
- **Do**: an exercise. Press **Check my answer** and the page tests your code.
  If it's not right yet, you get a hint. After a try, you can press **Show me an answer**.

## How to open it

**Online:** turn on GitHub Pages for this repository (Settings > Pages > Deploy from a branch > `main` and `/ (root)`).
Your course is then at `https://YOUR-NAME.github.io/software-engineering-space/`.

**On your computer:** download `index.html` and double-click it.

You need the internet, because the page downloads Python (Pyodide) and the fonts the first time.

## Good to know

- **Your progress saves in your browser.** Clearing your browser data, or using another browser, starts you at zero.
- **Ask for help:** inside the Claude app, Banana (Claude) explains your code in simple words.
  Everywhere else, the button copies a ready-made question that you paste into Claude.
- **Read to me** uses your browser's voice.
- **Bigger letters** makes all the text larger.
- Python runs in your browser with [Pyodide](https://pyodide.org) (version 0.26.4). Your code never leaves your computer.

## Change or add exercises

Everything is in `index.html`. Each exercise looks like this:

```html
<div class="code" data-mode="ex"><textarea>starting code</textarea>
<script type="text/x-python" class="chk">
assert "age" in globals(), "Hint the learner sees"
</script>
<script type="text/x-python" class="sol">
an answer that passes
</script></div>
```

The checker runs after the learner's code, in the same place. It can use:

- the learner's variables and functions,
- `_out`: everything their code printed,
- `_code`: their code as text.

The message after a failing `assert` is the hint the learner sees.
