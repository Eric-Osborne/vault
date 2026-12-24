# AGENTS.md: for any agent that arrives in this vault

This repository is meant to be public. Write only what anyone may read.

## Eric Osborne: the rules for words

1. This home is public and unofficial, a friend's tribute. Eric Osborne has not agreed to anything. Every page says it was set up by a friend before Eric Osborne was asked. Never "agreed", "partnered", "approved" or "official", and never an ask.
2. Only what Eric Osborne publishes publicly, or what a church page says in public, each with the page and the day.
3. No pronoun is used for Eric Osborne: say the name again.
4. No medical or therapeutic claim. Doses, ceremony practice, legal matters are pointed to, never retold.
5. EROS is only an internal key for this home. It is never the name of Eric Osborne's brand.

## The one rule for facts

**Only what the home publishes, with its page and the day it was read.** Open the page; do not write from memory, from a conversation or from another note.

## Read in this order

1. This file.
2. [`home.md`](home.md): the home's own note.
3. [`how/how-this-home-is-kept.md`](how/how-this-home-is-kept.md): branches, pull requests, who merges.
4. [`SCHEMA.md`](SCHEMA.md), before changing anything.

If a note does not say, say that it does not say.

## Add or correct a note

1. Work on a short branch. A thought that is not ready goes in [`inbox/`](inbox/README.md).
2. Change the note, its `sources` and its dates.
3. Run `python3 scripts/index.py`, then `python3 scripts/check.py`, then `python3 scripts/check.selftest.py`. Add `--live` to `check.py` when you changed an address. A refusal is fixed in the note, never by loosening the check.
4. Commit with the two credit lines ([the spec](https://github.com/drasticstatic/my-template/blob/main/AGENT-SYNC/README.md)); run `sh scripts/install-hooks.sh` once in a fresh clone.
5. Open a pull request into `main` and stop. A person merges, with a merge commit.

## What never goes in a public vault

Anything from a private repository, page, message, call, meeting, members' space or screen capture. Email addresses, phone numbers, wallet addresses, payment handles, meeting join links, keys or passwords. Anything about a person's health, recovery, money, housing or family that the person has not published. A note about what someone might want.

**Delete nothing.** Move it with `git mv`, or mark it retired.
