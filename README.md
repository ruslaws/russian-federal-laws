# Russian Federal Laws

[English](README.md) · [Русский](README.ru.md) · [日本語](README.ja.md)

This repository **preserves the history of each law**.

Usually, a law is available as a file containing its latest version. Here every law has a
history: when it first took effect, when each version was superseded and what replaced it, and when
the law ceased to be in force. All of this is recorded in **git** — the program that remembers
every step of file changes (developers usually use it; here it records a law's
history). The folder with such a history is called a **repository**. Every
record in the history is a **commit**: one log line with a date and a
description of what changed. One record per day, even if several events happen
that day.

The repository collects documents of five kinds: `Code`, `Law`, `Federal law`,
`Federal constitutional law`, `Constitution`.

## The history of a law

The versions of each law form a linked series. Commit messages record three
types of events in a law's history:

- **First entry into force** — the law took effect for the first time (its original
  version). Commit `Добавлен документ: …` ("Added document: …"), the file is created.
- **New version takes effect** — the previous version ceased to be in force and
  the new version took effect. Commit `Предыдущая редакция заменена: …`
  ("Previous version replaced: …"), the file is overwritten with the new text.
- **Ceasing to be in force** — the law ceased to be in force without a successor version.
  Commit `Документ … утратил силу с … в связи с …` ("Document … ceased to be in force on … because …"), the file is deleted.

Each commit is timestamped at **midnight Moscow time on the date of the
event**. In Russia, laws take effect at that time.

One day — **one commit**: all events of the day (laws taking effect, version
replacements, laws ceasing to be in force) are gathered into one shared commit; one day may
hold several events. This matters: laws that take effect on the same day are
usually related — the amending law and the amended one, a package of
amendments — and their history is read together, as one commit, not scattered
across the log.

That is why the history answers questions that usually have no short answer:
"what was in force on 1 March 2005?", "when did version X replace
version Y?", "which laws ceased to be in force in 2023?".

## What the main branch contains

The `main` branch contains **exactly one**
revision of every document in force — the latest one that took effect. A law in
force is always here. A law disappears from the folder in the commit that records when it ceased to be in force. Its history remains accessible
with `git log -- <file>`.

Until a revision takes effect, it is not in the repository: an adopted but not
yet in-force law does not appear in advance and is added in the commit for the day it takes
effect (together with the other events of that day). There are no
intermediate revisions "next to" the in-force one — they are visible only
through the history (for example, in a git history viewer).

## Directory layout

If you open the repository as an ordinary folder, you see year directories
(`1978/`, `1991/`, `2026/`, …) and inside them HTML files with the texts of the
laws (they open in any browser). This is the "current state": the latest
in-force revision of every document.

```
legal-git/
├── README.md                  # this file (English)
├── README.ru.md               # Russian version of this file
├── README.ja.md               # Japanese version of this file
├── 1978/                      # one file — the earliest document
├── 1988/ … 2025/
└── 2026/                      # last year, up to the latest date in the data
```

- The date of the act determines the year folder. When a new version takes
  effect, its file stays in the same year folder. The commit history shows
  when laws entered into force, when versions changed, and when laws ceased
  to be in force.
- A year folder disappears once it contains no documents in force.

## File name

In Russia, federal law numbering starts over each year, so `1-ФЗ` refers
to different laws in different years. The year of the act and its full number,
such as `17-ФЗ` or `1-ФКЗ`, are enough to identify the law.

Files are grouped by the year given in the act's date. Each filename starts
with the act's full date and number. Including the month and day lets the files
sort chronologically within each year.

The filename is designed to be easy to read:

```
YYYY/YYYY-MM-DD № <number> - <title>.html
```

- `YYYY-MM-DD` — the act's date (the law's own date, which may differ from the
  date recorded in the commit history);
- `№ <number>` — the document number; if there is no number (happens with old
  USSR/RSFSR laws), the `№ …` segment is simply omitted;
- `<title>` — the full title; titles longer than 120 characters are cut at a
  word boundary with an ellipsis.

Examples from this repository:

```
1991/1991-03-21 № 943-1 - О Государственной налоговой службе РСФСР.html
1991/1991-03-22 № 948-1 - О конкуренции и ограничении монополистической деятельности на товарных рынках.html
2026/2026-01-30 № 17-ФЗ - О внесении изменений в Закон Российской Федерации "Об учреждениях и органах…  (title cut at a word boundary)
```

If the document title changes, the act’s date and number stay the same.
Git detects the rename, and the file's history can be followed from the new
path.

## Reading the history

The history is usually viewed in a UI (a git history viewer): the commit list,
the date, what changed — the same thing the commands below show. A commit's
date is the moment a revision took effect (00:00 Moscow time); a line that
appeared in a 2016 commit was already in the text at that moment — the date in
the history shows when the line *entered the repository*, not when it was
written. The day has one commit: it gathers all laws and replacements that took
effect on that day.

If the command line is at hand:

```sh
git log -- '1991/1991-03-21 № 943-1 - О Государственной налоговой службе РСФСР.html'
# history of one law: entry into force, changes of version, and when it ceased to be in force

git log --follow -- '1991/1991-03-21 № 943-1 - О Государственной налоговой службе РСФСР.html'
# the same across a file rename: if the document title ever changes, the file
# is renamed in git, and --follow carries the history across both paths

git show <commit>
# what one commit changed; the day's commit may contain several laws at once —
# all events of that day

git ls-tree -r --name-only <commit>
# list the repository files as of the selected commit
```

## About commit SHAs

The history is rebuilt from scratch only when necessary, and rebuilding can
change commit SHAs.
A normal update only appends commits for later dates and leaves existing
commits intact. So a law is referred to by the file path, the event date and
the act number — those do not change on a rebuild,
unlike a commit's SHA.
