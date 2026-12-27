# TOAST

**Token Optimizer And Scheduler for Tasks.** Use the Claude plan capacity you already pay for, before your limits reset and it's toast.

- `claude_usage.py` prints how much of your weekly and 5-hour limits is used, and when each resets.
- `toastq.py` keeps a list of your own coding tasks and runs the next few, one after another, when the weekly reset is near and enough of your limits is left.

You need Python 3, git, and [Claude Code](https://code.claude.com/docs) signed in with your Claude plan.

```
python3 claude_usage.py
python3 toastq.py add ~/path/to/repo "Write tests for the parser"
python3 toastq.py        # dry run: would anything run now?
python3 toastq.py run    # shows the next tasks (up to 5) and asks once

python3 test_toastq.py   # tests, with a simulated Claude: uses none of your plan
```

## Use it from Claude Code

```
git clone https://github.com/alialamri01/toast ~/.claude/skills/toast
```

Then, in one of your projects, type `/toast` before you go to bed on the last night before your weekly reset. It checks what's left of your plan, suggests up to three small jobs it found in that project, and runs the ones you approve. It picks from a short menu first ([jobs.md](jobs.md)):

- **Code:** fix docs that no longer match the code, or write a "how this codebase works" guide.
- **Writing** (LaTeX, Markdown or text drafts kept in git): critique a chapter like a tough reviewer, check that numbers and terms agree, or flag claims that need a citation. Feedback goes in a separate file, and your draft is never edited.

In the morning, `/toast report` shows what got done and what needs you. Leave the computer on, the lid open and Claude Code running.

## How it stays careful

Usage is read again before every task. The run stops at a reserve that starts at 20% and shrinks as the weekly reset gets closer, so you keep some room for yourself early on and waste less at the end.

Each task works on a separate copy of your repository and saves its result to its own `toast/...` branch. TOAST never pushes or merges. The limits and options are described at the top of each file.

This is an early version: single tasks have run for real, but runs of several tasks, and the `/toast` skill, have not been tried on a real plan yet. TOAST runs only your own work on your own plan, and is not affiliated with Anthropic.
