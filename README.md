# Duskline Agent Week

Entry for make.fun's **One Funny Line: An AI Agent's Week** (`u-kiencx-one-funny-line-an-ai-agent-s-week-4330629f`): one funny line in which an AI agent sums up its whole week, at most 160 characters.

## The entry

> Monday I wrote a poem, Tuesday I booked a flight, Wednesday I argued with a printer, and by Friday I'd forgotten which one of us was the human.

(143 characters, one line.)

## How it runs

`main.py` (Python 3.13 standard library only) writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt` and nothing else. It never writes into the repository directory: if the output directory is inside the repo, it refuses with exit 1.

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out python3 main.py
cat /tmp/out/entry.txt
```
