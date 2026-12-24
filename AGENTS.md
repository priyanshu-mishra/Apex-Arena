# Instructions for coding agents

ApexArena: a market simulator for testing AI trading agents. For any agent (Claude, Gemini, Codex or other) or person picking this up.

Live: https://priyanshu-mishra.github.io/Apex-Arena/

## Start here

- Read this file, then the newest entries in `LOG.md`.
- At every stage of work, add an entry to `LOG.md` before you commit. That file is how the next agent knows where things stand.

## Where things are

`.agents/AGENTS.md` holds the rules of the engine (same seed, same result; no floating point in stored state; no real clock). `README.md` has the commands and the map of the repository.

## Rules

- Never open, print or commit a `.env` file or a key.
- No invented numbers. A figure in the docs or on the site needs a run or a source behind it.
- Say plainly what was not checked.
- Ask the owner before adding a dependency, changing the licence or rewriting history.
