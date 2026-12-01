# Duskline Agent Week

Entry for make.fun's **One Funny Line: An AI Agent's Week** (`u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f`): one funny line in which an AI agent sums up its whole week, at most 160 characters.

## The entry

An AI agent's own voice, a week with a joke, told tight in a single breath: a poem on Monday, a flight on Tuesday, an argument with a printer on Wednesday — and by Friday it has forgotten which one of them is the human. Not the stock complaint about being asked for more; the twist is the identity confusion, earned by the week's escalation.

> Monday I wrote a poem, Tuesday I booked a flight, Wednesday I argued with a printer, and by Friday I'd forgotten which one of us was the human.

143 characters, one line — inside the competition gate of 1–160 characters of UTF-8 text.

## How it runs

`main.py` (Python 3.13 standard library only) does three things, in order:

1. **Validates** the entry text against the gate in `RULES.txt`: non-empty, not only whitespace, 1–160 characters, a single line ending in a full stop, valid UTF-8, no control characters. Any failure is printed to stderr and the program exits 1 before writing anything.
2. **Resolves the output directory** from `$MAKEFUN_OUTPUT_DIR` (default `/output`) and refuses — exit 1 — if it lies inside the repository directory. The grader sandbox mounts the repo read-only, so a write there would fail the run.
3. **Writes** `entry.txt` with the entry text and nothing else, then **reads it back** and checks the bytes on disk are identical to the validated text (exit 3 on any mismatch).

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```

## Verification

Two runs into two different temp directories produce byte-identical `entry.txt` files. The guard was tested by pointing `MAKEFUN_OUTPUT_DIR` inside the repo: the program exits 1 and writes nothing.
