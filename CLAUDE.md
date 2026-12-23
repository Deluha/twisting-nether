# Guide for dev sessions

*Hallucinesia* is a map of things that AIs made up, each with its proof. Before writing any code, read `ROADMAP.md` for the status and the next step, and `docs/DESIGN.md` for how the map works and why.

## Rules that always hold

- You are an AI working on a map of things AIs made up. Never write a fact, date, quote or link from memory. Open the source, and run the check that finds each quote in it.
- A thing needs proof that an AI came up with it and proof that it isn't real. Drawings and texts add nothing that the sources don't say.
- Follow "Rules that protect people" in the design document. When in doubt about a real person, leave it out.
- Some names are written nowhere except encrypted in `sealed/`: package names that somebody could still register, decoys, and held-back things. That covers records, documents, commit messages, logs, issues and pull requests.
- The title, first line and share card of every page, and the first line of every record, make clear that the thing isn't real, or that it wasn't until an AI described it. A person is "a character AIs keep inventing".
- A thing's id never changes and is never reused. After the public preview, its position never changes either.
- Every page works on an upright phone, with only a keyboard, and as plain text. Nothing is shown by colour or movement alone.
- The site loads nothing from other sites and tracks nobody.
- API keys and the passphrase never go into the repository or a chat. Every key that costs money has a spending limit, and only the owner raises it.
- On the map and the site, use no Warcraft names, places, characters, art, sounds or quotes. "Names and inspiration" in the design document describes the one exception.

## Working order

- Take the first unticked step in `ROADMAP.md`. Don't start Milestone 2 until the owner confirms the result of the test in step 1.6.
- Steps marked **Owner** need the owner. Ask instead of working around them.
- Before ending a session, run the tests, tick finished steps, update the status and next step, and log any changed decision.
