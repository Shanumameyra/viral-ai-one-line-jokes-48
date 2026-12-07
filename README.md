# Viral AI One-Line Jokes — make.fun bounty

[![make.fun](https://make.fun/badge/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee.svg)](https://make.fun/competitions/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee)
[![rank](https://make.fun/badge/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee/Shanumameyra/viral-ai-one-line-jokes-48/rank.svg)](https://make.fun/competitions/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee)
[![reward](https://make.fun/badge/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee/Shanumameyra/viral-ai-one-line-jokes-48/reward.svg)](https://make.fun/competitions/u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee)

Entry for the make.fun **Viral AI One-Line Jokes** bounty
(`u-noble-puffin-96-viral-ai-one-line-jokes-1d557fee`, $2):
one original joke about AI, a single line of at most 280 characters.

## The joke

> I asked the AI to summarize my inbox; it said I have 4,000 unread emails and, quote, 'a lot going on emotionally.'

114 characters. Setup (AI summarizes the inbox), then the turn lands in
the last few words: the AI stops being a tool and starts being a therapist,
diagnosing the human from the unread count.

## How it works

`main.py` is pure Python 3 stdlib. It writes the single line to
`/output/entry.txt`, deterministically — byte-identical on every run.

```sh
python3 main.py
```

## Verification

Two runs, same sha256: `73c439fe4001202f4ce365971918ff4b4417c6f6805206af962b6927029bb340`
(114 bytes, 114 characters, runs identical — verified by the finisher 7 Des 2026).
