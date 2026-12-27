# Job menu

Pick from here first. Each job has a check (when to offer it) and a task (what to queue).

Replace every CAPITALISED placeholder with real paths, relative to the top of the repository. Keep the task on one line. Don't offer a job whose check fails, or one that already has a `toast/...` branch waiting for review (`git branch --list "toast/*"`).

Jobs that give feedback write it to a new file in `toast-notes/` and never edit the draft itself. A critique is only useful if the author decides what to do with it.

## Code projects

### Fix outdated docs

Check: there is a README or docs page, and you found at least one place where it disagrees with the code (a command, option, path, name or default). Name that place when you suggest the job.

Task:
> Compare DOC_FILES with the code they describe, mainly CODE_FILES. Fix statements the code clearly contradicts, such as commands, options, file paths, names and defaults. Edit only DOC_FILES, never the code. Keep the wording and structure of everything that is still right. If it is unclear whether the docs or the code are wrong, don't change it. In your summary, list each fix with the code file and line that proves it, then the unclear cases.

### Write a "how this codebase works" guide

Check: the project has several source files and no document that already explains its structure. For a large project, name the one part the guide should cover, so the job fits its budget.

Task:
> Write a guide for a developer who is new to this project, in the new file GUIDE_FILE, covering SCOPE. Explain what it does, the main parts and which files hold them, what happens step by step in one typical use, and where to start for two or three common changes. Name real files and functions, and state only what you read in the code. End with a short list of things you could not work out. Keep it under 1000 words and change no other file.

## Writing projects

Offer these only if the project really contains a draft: a paper, thesis chapter, report or article with paragraphs of the user's own text, in a format like LaTeX, Markdown or plain text. A README, code docs, notes, a bibliography or an empty template doesn't count. Word files can't be read, so say so if that is all there is. Pick one chapter or paper per job, and prefer the one changed most recently.

### Critique a draft like a tough reviewer

Check: the draft is far enough along to have an argument, not just headings and stubs.

Task:
> Read DRAFT_FILES as a demanding but fair expert reviewer. Write the review to the new file toast-notes/critique-NAME.md and change no other file. Start with the main claim as you understood it. Then give at most five major problems, most serious first, and then minor ones. For each, quote the passage, give its file and line, say why a reader would object, and suggest what would fix it. Judge the argument, the evidence and the clarity. Say where you lack the field knowledge or data to judge. Finish with what already works and should stay.

### Check that numbers, terms and claims agree

Check: the draft has at least two parts that repeat the same facts, such as an abstract, main text, tables or captions.

Task:
> Check that DRAFT_FILES agree with themselves across the abstract, main text, tables and captions. Look for numbers, sample sizes, units, defined terms, abbreviations and claims that differ between places. Write the results to the new file toast-notes/consistency-NAME.md and change no other file. For each mismatch, quote both passages with file and line. Don't guess which one is right. List separately anything that may just be rounding or a different subset. If you find no mismatch, say so and list what you compared.

### Flag claims that need a citation

Check: the draft makes factual claims about other work or the world.

Task:
> Find statements in DRAFT_FILES that a reader would expect to have a citation but that have none. Skip common knowledge, the author's own results and claims already cited nearby. Write the results to the new file toast-notes/citations-NAME.md and change no other file. For each, quote the statement, give its file and line, and say what kind of source would support it. Never name, suggest or invent a specific paper, author or DOI, except an entry already in the project's own bibliography, and then say that its fit must be checked.
