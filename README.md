# News Skills

[![tests](https://github.com/news-community/news-skills/actions/workflows/test.yml/badge.svg)](https://github.com/news-community/news-skills/actions/workflows/test.yml)
[![License: MIT-0](https://img.shields.io/badge/license-MIT--0-blue.svg)](LICENSE)
[![ClawHub: local-news-api](https://img.shields.io/badge/ClawHub-local--news--api-orange.svg)](https://clawhub.ai/alaskanews/skills/local-news-api)
[![alaska.news uptime report](https://sitesinthewoods.com/badge/alaskanews-com.svg)](https://sitesinthewoods.com/status/alaskanews-com)

Open, read-only tools for building on community newsroom reporting, from Communities News.
The example newsroom throughout is **Alaska News** at [alaska.news](https://alaska.news),
whose public API is `https://alaska.news/api/v1`. It is the first newsroom on the platform and
the default, not the only one the tools can reach.

## The problem

A community journalist who wants to build on local reporting that already exists has to
re-find it by hand: scroll the site, guess at search terms, and hope they remember which
meeting a quote came from. Upcoming hearings live on a different page from the coverage of
the last one. And the terms under which any of it can be quoted sit in a `robots.txt` that
nobody reads.

## What this does about it

One read-only client over a newsroom's public API, with eighteen modes covering what is
published, what is coming up, what happened nearby, who said it, and what was reported before. Every output ends
with where to go next, and carries the newsroom's **own** machine-readable usage terms,
fetched at run time rather than compiled in, so the tool cannot print one newsroom's terms
over another's reporting.

Two task skills are built on that client. **`meeting-prep`** gets you ready for a public meeting:
what is coming up on a topic, the official notice, the coverage so far and what was said last time.
**`cite-check`** checks the quotes in your draft against the meeting record and the newsroom's
articles, and writes the citations.

Everything here is **read-only**. It consumes the public API; it does not submit, edit, or
write back to the platform. On your own machine each skill writes one file, and only when you
ask: `brief --out FILE`, and `--out FILE` in the other two, replacing a file already at that path.

| Skill | What it does |
|-------|--------------|
| [`skills/local-news-api`](skills/local-news-api/SKILL.md) | **Local News API**: a read-only client for a newsroom's public API (for example `https://alaska.news/api/v1`). 18 modes: `check` (what your key reaches), `digest` and `browse` (what's published; `digest --date` for one day's stories, a summary each; `browse --since` for what is new on a beat), `near` (recent stories nearest a point you give), `search` and `angles` (five-Ws discovery), `brief` (a research brief before writing), `article`, `transcript`, `events` (upcoming meetings, hearings and comment deadlines), `people` and `person` (the Who axis), `topics` and `tags` (beats and subjects), `rag` (answer plus traceable citations), `clips` (the quotable clips from an article or a meeting) and `clip`, and `communities`. |
| [`skills/meeting-prep`](skills/meeting-prep/SKILL.md) | **Meeting Prep**: get ready for a public meeting. Meetings, hearings and comment or appeal deadlines coming up on a topic, each with its official notice and the coverage already linked to it; with a key, what was reported, what was said at earlier meetings and who is on the record. The calendar part needs no key. |
| [`skills/cite-check`](skills/cite-check/SKILL.md) | **Cite Check**: check the quotations in a draft against the newsroom's meeting transcripts and articles (verbatim, close, or not found in what was searched), flag a transcript speaker who differs from your attribution, and write citations with backlinks. Sends only the quoted words, never the draft; `--dry-run` shows what would be sent. |

## Install

These are [Agent Skills](https://agentskills.io) skills, so installing one means putting its
skill directory where your agent looks for skills.

**From ClawHub**, where it is published as
[`local-news-api`](https://clawhub.ai/alaskanews/skills/local-news-api) by `alaskanews`. For OpenClaw, or any
agent that reads a `skills/` folder in your working directory:

```bash
clawhub install local-news-api
```

**Claude Code, from ClawHub**, into your personal skills folder:

```bash
npx clawhub install local-news-api --workdir ~/.claude
```

Use the plain slug. `@alaskanews/local-news-api` also resolves, but installs into a nested
`skills/@alaskanews/local-news-api` that Claude Code does not look in.

**Claude Code**, from this repository, all skills in it:

```bash
git clone https://github.com/news-community/news-skills.git ~/.claude/skills/news-skills
```

**Claude Code**, just this one skill, symlinked so `git pull` keeps it current:

```bash
git clone https://github.com/news-community/news-skills.git ~/src/news-skills
ln -s ~/src/news-skills/skills/local-news-api ~/.claude/skills/local-news-api
```

**`meeting-prep` and `cite-check` are not on ClawHub yet.** Install them from a clone the same way,
for example `ln -s ~/src/news-skills/skills/meeting-prep ~/.claude/skills/meeting-prep`.

**Other agents**: point yours at `skills/local-news-api/`, or skip the agent entirely and run the
CLI directly as below. It is a plain Python program and does not need an agent to be useful.

If you already have a skill named `local-news-api`, install this one under a different directory
name. The frontmatter `name` is what most clients key on, so two skills sharing it is the
thing to avoid, not two directories.

Then set a key:

```bash
cp .env.example .env.local     # then edit it
# or, from anywhere:
export COMMUNITIES_NEWS_API_KEY=cn_...
```

## Quickstart

```bash
# 1. Recent stories, or one day's with a summary each, no key needed:
python3 skills/local-news-api/scripts/local_news_api.py digest
python3 skills/local-news-api/scripts/local_news_api.py digest --date today

# 2. Get a key at alaska.news/profile/settings -- TICK "READ-ONLY" -- then:
export COMMUNITIES_NEWS_API_KEY=cn_...

# 3. See what your key reaches:
python3 skills/local-news-api/scripts/local_news_api.py check

# 4. Search, then work a story across the five Ws:
python3 skills/local-news-api/scripts/local_news_api.py search "port of alaska settlement" --since 2026-01-01
python3 skills/local-news-api/scripts/local_news_api.py angles "port of alaska" --intent track
python3 skills/local-news-api/scripts/local_news_api.py brief "port of alaska" --out brief.md

# 5. What can you still show up to, or still file comment on?
python3 skills/local-news-api/scripts/local_news_api.py events --days 14

# 6. Work an actor, or a beat, and what is new on it since a day:
python3 skills/local-news-api/scripts/local_news_api.py people "dunleavy"
python3 skills/local-news-api/scripts/local_news_api.py browse --tag transportation --since 2026-11-16

# 7. Recent stories nearest a point (no key), and the quotable clips from an article:
python3 skills/local-news-api/scripts/local_news_api.py near 61.22,-149.90 --radius 25
python3 skills/local-news-api/scripts/local_news_api.py clips --article <article-id>

# 8. Get ready for a meeting, or check the quotes in a draft:
python3 skills/meeting-prep/scripts/meeting_prep.py "port of alaska"
python3 skills/cite-check/scripts/cite_check.py draft.md --dry-run
```

**Tick "Read-only" when you create the key**, and know its one cost: `rag` will not work, because
its read-only query is an HTTP `POST`. The guarantee is the server's, not this code's: it rejects
every write a read-only key attempts, so the key cannot change anything. It is still a credential;
if it leaks, whoever has it can read what it reaches and spend its rate limit, so revoke it. `check`
reports which kind you hold.

Python 3, standard library only. No dependencies to install for the tool itself. Verified on
3.11, 3.13 and 3.14; CI also runs 3.9, the intended floor. See
[`skills/local-news-api/SKILL.md`](skills/local-news-api/SKILL.md) for the full guide.

## Built on the Agent Skills standard

Every skill here follows the [Agent Skills specification](https://agentskills.io/specification):
a directory containing a `SKILL.md` of YAML frontmatter plus Markdown instructions, with an
optional `scripts/` beside it. The layout of `skills/local-news-api/`:

```
skills/local-news-api/
  SKILL.md           # required: frontmatter + instructions
  scripts/           # optional: the client and its tests
  references/        # optional: loaded on demand, not on every run
```

The format was originally developed by Anthropic and released as an open standard, and has
been adopted by a growing number of agentic clients; the site's Client Showcase lists them.
Writing to the standard rather than to one client is the point: the same directory works
wherever the standard is read.

The frontmatter here uses the spec's own fields, including `license`, `compatibility` and
`allowed-tools`, and puts version, author, homepage and repository under `metadata`, which is
where the spec puts arbitrary extras. Tests assert the spec's constraints (name shape and
length, description length, metadata being a flat string map) so the file cannot drift out of
conformance quietly.

The spec also recommends keeping `SKILL.md` under 500 lines and 5,000 tokens, since that body
loads into an agent's context on every run. A test enforces that budget, and provenance that a
reader may want but an agent never needs lives in
[`references/`](skills/local-news-api/references/) instead.

## Standalone

**This repository is fully standalone.** It has no dependency on any private repository, no
build step, no package to install, and no shared library. The client is a single Python file
using only the standard library, and its tests run with `pytest` and nothing else.
`meeting-prep` and `cite-check` each ship a byte-identical copy of that file, because an installed
skill has only its own folder; a test fails when a copy differs, and
`sh scripts/sync-shared-client.sh` brings them back into line.

It is developed inside a private monorepo, which is an implementation detail of how it is
maintained and not a requirement for using it. If you cloned this and it works, it works.

## Other newsrooms

alaska.news (API `https://alaska.news/api/v1`) is the **default**, not a limit. Every
newsroom on the platform serves the same API at its own domain, so `NEWS_SITE` and
`NEWS_COMMUNITY` point the same tool at another newsroom on it, and the usage
terms are read from whichever newsroom you point at rather than baked in. Today Alaska is the
only one live, so this is a door rather than a road.

## Tests

```bash
pip install pytest
python3 -m pytest skills/local-news-api/scripts/test_local_news_api.py -q
python3 -m pytest skills/meeting-prep/scripts skills/cite-check/scripts tests -q
```

Offline: no key and no network required (`LOCAL_NEWS_API_LIVE=1` adds a few tests that call the
real site). CI runs them on every push, across Python 3.9-3.13.
They cover the client, and also `SKILL.md` itself: conformance to the Agent Skills spec, the
progressive-disclosure size budget, that every relative link resolves, and parity in both
directions between the modes the CLI registers and the modes this repo documents.

## Terms

Content from a newsroom is governed by that newsroom's own machine-usage terms, which this
tool reads from its `robots.txt` `Content-Signal` (falling back to `llms.txt`) on every run
rather than assuming them. alaska.news currently declares **`ai-train=yes`** (training is
permitted), **`search=yes`** and **`ai-input=yes`** (you may quote it with attribution and a backlink).
Every command prints whatever the newsroom actually declares, and says so plainly if it cannot
read them. If you publish anything sourced here, name the newsroom and link the source. Those
content terms are separate from this repository's code license below.

## Contributing

Issues and pull requests are welcome, from people and from agents alike.

- [CONTRIBUTING.md](CONTRIBUTING.md): how to run the tests, what a new mode needs, and the rules the
  suite enforces.
- [AGENTS.md](AGENTS.md): the same ground, condensed for AI coding agents working in this repo.
- [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md): how we expect people to treat each other here.
- [SECURITY.md](SECURITY.md): what the client does with your key, and how to report a
  vulnerability privately rather than in a public issue.

If your key cannot reach something you expected, an issue with the output of `check` is genuinely
useful: it prints statuses, never your key.

## Changelog

[`CHANGELOG.md`](CHANGELOG.md) records what changed in each version, and is what the `version`
in each skill's frontmatter refers to. Each skill has its own version.

## License

The code in this repository is released under the [MIT No Attribution License](LICENSE)
(MIT-0): use, modify and redistribute it, commercially or not, with no attribution required. This
covers the tool, not the reporting it retrieves (see Terms above), and it is why the skill can be
listed on registries such as ClawHub, which publish every skill under MIT-0. The newsroom's
content still carries its own terms, attribution included.
