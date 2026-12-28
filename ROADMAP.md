# Roadmap

*Hallucinesia* (working title) is a map of the world that AI thinks is real. How it works, and why, is in [docs/DESIGN.md](docs/DESIGN.md).

- **Status:** planning finished on 2026-12-23. Nothing is built yet.
- **Next step:** 1.1. It can start: the shared cloud environment `open-source-dev` now reaches the sites these documents link to. It can't finish until `web.archive.org` is allowed as well.

| Phase | What comes out | Finished when |
|---|---|---|
| 1. The map | About 55 things AIs made up, on seven islands, each with its proof and a first count of who believes in it, at a public web address | Version 1.0 is out |
| 2. Belief | A count that repeats every month, so things fade, crumble and come back, and a slider that shows the past | The count has run by itself three months in a row |
| 3. Open borders | A map anyone can add to and look things up in, with several hundred things | The third wave is on the map |

## Working from this file

Each numbered step is meant to fit one dev session. In a session:

1. Read the design document, then take the first unticked step.
2. Work until its *done when* line is true. Some later steps don't have one yet. Write it before starting them.
3. Tick the step, update the status above, and add any changed decision to the log at the bottom.

If a step turns out to be too big, split it with letters, such as 2.1a and 2.1b, so that the other numbers stay the same. Parts marked **Owner** need a person, because they involve accounts, money, real phones or real visitors.

## What later phases need from Phase 1

Phases 2 and 3 only work if Phase 1 makes these choices from the start.

| In Phase 1 | Because later |
|---|---|
| Never change or reuse a thing's id | Counts, shared links and the look-up tool all point to it |
| Never move a thing after the public preview | The slider shows the same place at different times, and people remember where things are |
| Record what each source shows, and quote it | The look-up tool has to answer "how do you know?" |
| Keep browser code out of the records and the count | The same files feed the site, the monthly job, the command line and the connector for AI assistants |
| Keep every question, answer, AI version and date from the first count on | Later counts can only be compared with complete earlier ones |
| Hold back one in ten of the things we find, decided by a draw | Only things that were never published can show whether our own map makes the others fade |
| Say in every title, first line and share card (the preview of a shared link) that the thing isn't real | Search engines and future AIs will read the pages without their surroundings |
| Get our own web address before going public | Shared links must outlive the hosting, and GitHub doesn't redirect a site when its repository is renamed |

## Phase 1: the map

### Milestone 1: one island worth visiting

Put eight very different things on one small island, and find out whether people want to explore it.

- [ ] **1.1 Eight things with proof.** Set up the project, the record format and the automatic checks. Open and read every source for the first eight things in the design document, save an archived copy, and write each record in our own words. Open every other link in these documents as well, and correct or delete what the page doesn't say. **Owner:** before this step can finish, allow `web.archive.org`, where the Internet Archive saves and serves copies, in the network settings of the shared cloud environment `open-source-dev`. A session can't add it. The sites these documents link to have been allowed since 2026-12-28. A source on any other site needs that site added first, and a change applies to every project that uses the environment. Four sites turned away an automated request to their home page that day: `law.justia.com`, `www.snexplores.org`, `cybernews.com` and `www.eweek.com`. The first two hold sources for *Varghese v. China Southern Airlines* and "Education governance and datafication". If their pages are refused too, use another source that shows the same, or ask the owner to open them.
  *Done when* all eight records pass the checks and every link in these documents has been opened. A record must fail if it lacks proof that an AI came up with the thing, lacks proof that it isn't real, states a fact without a source, or quotes words that aren't in its source. Things that didn't hold up have been replaced.
- [ ] **1.2 The counting tool.** A command that asks, sorts and adds up as described under "Reference: the trial count" in the design document, and that can be run again for new things. This step also makes the decoys, picks the real but little-known things and seals the lists. Pretend AIs stand in for real ones, so it costs nothing. **Owner:** before this step, choose a passphrase for the sealed lists.
  *Done when* the tool gives the right result for pretend AIs that believe everything, nothing or only some things, the sealed lists are saved with the Internet Archive, and a search through the repository and the logs finds no decoy in plain text.
- [ ] **1.3 The trial count.** Ask the eight AIs, sort the answers and add up. **Owner:** before this step, open an account with a service that sells many companies' AIs, and make a key with a spending limit of US$20. During it, sort 50 answers yourself, which takes about a quarter of an hour.
  *Done when* the results and the real bill are in the design document, next to the outcome for each kind of thing and what it means for the plan.
- [ ] **1.4 The island, plainly drawn.** All eight things on one island, with dragging, zooming, a card and a page for each thing, the text view, and one plain share card that every page uses for now.
  *Done when* every thing can be found and its proof opened by touch on a 360-pixel-wide screen, with only a keyboard, and with the drawing switched off.
- [ ] **1.5 The finished look.** The island and everything on it is drawn in points of light, using the first few parts of each island's kit. How firmly a thing holds together comes from the trial count.
  *Done when* this island looks like the finished site, and solid, fading and crumbled things can be told apart in a black-and-white picture with nothing moving. Use a pretend count for any state the trial didn't produce.
- [ ] **1.6 In front of people.** Publish it with GitHub Pages, hidden from search engines, together with a page that measures speed. **Owner:** open that page on your phone and pass on the numbers. Then give the link to five people who don't know the project, watch them use it, and explain nothing.
  *Done when* the measured speed is in the design document, and what the five people did and said is written down without their names. If the phone misses the speed targets, draw fewer points and measure again before anybody else sees it.

**Stop and decide here.** Carry on only if at least three of the five open three or more things without being asked, can say in their own words what this place is, and ask what else is there. If not, rework the look, the choice of things or the first screen, and test again. Everything after this makes more of whatever this island is.

**No key yet?** Then do step 1.4 straight after step 1.2, and wait. Steps 1.5 and 1.6 need the result of the trial count.

### Milestone 2: seven islands and a public preview

- [ ] **2.1 The islands.** Seven islands and the space between them, a search box, and a button that takes you somewhere at random. The first eight things move to their own islands. Nothing moves after the preview, so leave room for about 150 things on the courthouse and 60 on every other island, and let a script choose the places. Only what is near the visitor gets loaded.
  *Done when* a visitor can get from any thing to any other by touch, by keyboard and in the text view, and a test world with 500 blank, nameless things still meets the speed targets. **Owner:** measure it on the same phone.

Then one island per step. Each step looks for new things until its island has about eight. For each one, a draw decides whether it is held back, before its name goes into any public file. The step then checks and archives the sources, writes the records, finishes the island's kit of parts and runs the trial count for the new things. If a company has replaced its AI since the last count, the new one first answers the decoys and real things of that kind. The design document says where to look first.

- [ ] **2.2 The courthouse.** It has the best evidence, because courts publish their orders. Its things are the first to share a source, so add the threads here.
- [ ] **2.3 The library.**
- [ ] **2.4 The wilds.**
- [ ] **2.5 The town.** The texts from the trial count list more names to look into, but each one still needs a public source.
- [ ] **2.6 The academy.**
- [ ] **2.7 The workshop.** Check every package name with its registry first. If somebody could still register it, leave it out and don't write it down.
- [ ] **2.8 The counter.** The trial count left promises out. Before counting them, word a question, make four decoys and pick two real promises that few people know.

*Each is done when* its records pass the checks, its count is in the results, and somebody new can tell from the drawing alone what kind of thing lives there.

- [ ] **2.9 The harbour.** Everything that changed something in our world has a line running here, with one sentence on what it did. Things that became real stand on the far side.
  *Done when* the harbour shows every thing whose record says that it escaped, and Soundslice's text tab import has both its empty outline and its place on the far side.
- [ ] **2.10 Public preview, version 0.1.** A README with a short recording, feedback through GitHub issues, and an address for corrections and removals. **Owner:** settle the title, the repository's name, the web address and the contact address.
  *Done when* the map is public at its permanent address, and a test message to the contact address has arrived. From now on nothing on the map moves.

### Milestone 3: version 1.0

- [ ] **3.1 Open to everybody.** Go through the whole site with a screen reader, with only a keyboard, with reduced motion and at high contrast, and fix what gets in the way.
  *Done when* a whole visit works in each of these four ways, from the first screen to a thing's proof and on to another island.
- [ ] **3.2 Share cards.** Every thing gets its own picture for link previews, in place of the plain card.
  *Done when* the picture alone, without the link's title, makes clear that the thing isn't real.
- [ ] **3.3 Sources that last.** A weekly job opens every source and looks for its quotes. If a page has gone or changed, the site points to the archived copy and the job opens an issue.
  *Done when* a source that is broken on purpose in a test is noticed and replaced by its archived copy.
- [ ] **3.4 Release.** A session that didn't write the records reads every one of them against its sources. Then one last test with five new people, and version 1.0. **Owner:** find the five people and announce the release.
  *Done when* every fact has been read again in its source, and none of the five took an invented thing for a real one.

## Phase 2: belief

Phase 1 counts each thing once, with few decoys. Phase 2 makes the count good enough to rely on and repeats it every month.

### Milestone 4: a count to rely on

- [ ] **4.1 The sorter.** The trial compared the sorter with a person on 50 answers. A count that runs by itself needs a stricter check. **Owner:** sort 100 answers by hand, without seeing what the sorter chose. It takes about half an hour.
  *Done when* the two agree on at least 95 of the 100. If they don't, improve the sorter's instructions and test it on 100 other answers.
- [ ] **4.2 The full panel.** Ten AIs from ten companies, with ten decoys and five real but little-known things for every kind we ask about. Check each company's terms before publishing its AI's answers.
  *Done when* every AI has taken the full test, and the site shows which AIs count for which kind.
- [ ] **4.3 Every month, by itself.** A scheduled job asks, sorts, adds up and opens a pull request, which is a proposed change that a person accepts or turns down. It says what changed, without naming anything held back, and it stops at its spending limit. **Owner:** agree the monthly budget, and add the key and the passphrase to GitHub's secrets.
  *Done when* a full count finishes without help, and one that breaks off halfway changes nothing on the map.
- [ ] **4.4 Fading, ruins and returns.** The map follows the count, and a ruin keeps its page, its proof and the date it crumbled.
  *Done when* a pretend series of counts in the tests makes a thing fade, crumble and come back.

### Milestone 5: time

- [ ] **5.1 The past.** Older AIs whose makers released them to the public can still be asked. Give a handful of them, as far back as 2023, the same questions and the same test, and place each result in the year its AI came out. Find out first who still offers them, and at what price.
  *Done when* the page of each thing shows who believed in it, year by year.
- [ ] **5.2 The slider.** Drag it, and watch the world form, spread and wear away.
- [ ] **5.3 The monthly report.** What crumbled, what came back and what is new, as a page and as a feed people can subscribe to. It is written from the count alone.
- [ ] **5.4 Does the map change the world it shows?** Compare the things on the map with the ones held back, and publish the answer either way. This needs twelve monthly counts, so pass over it until then and start Phase 3. By then only about five things are held back, which is enough to notice a very large effect and nothing smaller. Repeat the comparison after each wave.

## Phase 3: open borders

### Milestone 6: anyone can add a thing

- [ ] **6.1 "I found something."** A form that asks for the source, what the AI said, and how we know it isn't real. Invented package names go through a private channel instead, because a public report would hand them to attackers.
- [ ] **6.2 Adding by pull request.** A guide to adding a thing, with the automatic checks doing most of the review. A person always has the last word.
  *Done when* somebody outside the project has added a thing by following the guide alone.

### Milestone 7: is it real?

- [ ] **7.1 Open data.** Every record and every count as files other projects can use, with a version number and a promise about what won't change.
- [ ] **7.2 The look-up tool.** Give it a name, and it shows the proof that an AI made it up. It comes as a page, as a command-line tool, and as a connector (an MCP server) that lets AI assistants check before they cite something.
  *Done when* an assistant with the connector catches an invented ruling from the map. The tool never says that something is real. The best it can say is "not on the map".

### Milestone 8: more things, in three waves

Each wave adds about a hundred things. It takes several sessions and is planned in detail when it starts.

- [ ] **8.1 Wave one: the courthouse archive.** Work through Damien Charlotin's database of more than 2,400 court cases. Ask its author first, and credit it.
- [ ] **8.2 Wave two: other languages.** AIs make things up in every language, and the map will have been English until now. Every record needs somebody who can read its sources.
- [ ] **8.3 Wave three:** what visitors found, and more of whatever they liked most.

### Milestone 9: extras, if we still want them after wave one

- [ ] **9.1 Real or not?** Five names a day, some from the map and some real. Ship it only if testers come back the next day.
- [ ] **9.2 Made real.** A small package that contains some of the functions AIs keep inventing, written so that they finally work.

## Decisions for the owner

| Decision | Needed by | Suggestion |
|---|---|---|
| Cloud environment | 1.1 | Decided on 2026-12-28: the shared `open-source-dev`. It reaches the sites these documents link to. Still open: allow `web.archive.org` in its network settings, because steps 1.1 and 1.2 save copies there. |
| Passphrase for the sealed lists | 1.2 | A new one that protects nothing else. Save it as an environment variable of that cloud environment, where sessions of the other projects that share it can read it too, and keep a copy, because nobody can open the lists without it. |
| Service and key for asking AIs | 1.3 | OpenRouter. One key reaches the AIs of many companies, at [their list prices plus a 5.5% fee](https://openrouter.ai/pricing) when you buy credit. The trial count should cost US$4 to 11, and the rest of Phase 1 US$5 to 15. Save the key in the cloud environment under *Network secrets*, which adds it to requests without showing it to the session. Never paste it into a chat. |
| The title | 2.10 | "Hallucinesia". Nothing turned up under that name in a web search, on GitHub or in two package registries, but app stores and trademarks haven't been checked. |
| The repository's name | 2.10 | Rename it to match the title, because "Twisting Nether" is Blizzard's. GitHub [redirects links to a renamed repository, but not to its site](https://docs.github.com/en/repositories/creating-and-managing-repositories/renaming-a-repository). |
| Web address | 2.10 | Buy a domain. Shared links depend on it, and it lets us change hosting later. |
| Contact address for corrections | 2.10 | An address on the new domain, so that no private one is published |
| Monthly budget for the count | 4.3 | Decide from the real bill of step 1.3. The estimate is US$13 to 37 a month for about 50 things. |

Until step 1.3 nothing costs money. After it, the running costs are the count and the domain.

## Risks

| Risk | What we do about it |
|---|---|
| It turns out to be a gallery and not a world | The stop after step 1.6, before any more content is made |
| AIs agree with whatever they are asked, so belief means nothing | Decoys, tried out in step 1.3 before anything depends on them |
| Luck looks like belief | A thing has to beat every decoy of its kind, and it changes only when two counts in a row agree |
| Most things are ruins on the first day | Step 1.3 shows the mix before the look is designed. What several AIs made up on their own should last longer, so we look for more of that. |
| The AI writing the map makes things up itself | Every fact names its source, a check has to find every quote in the page, and a fresh session reads it all again in step 3.4 |
| Somebody takes a page for the truth | Every title, first line and share card says the thing isn't real |
| A real person gets hurt | The rules in the design document, and removal on request |
| We hand attackers a list of package names | Names that are still free are never written down, except encrypted |
| Sources disappear | Archived copies from step 1.1, and a weekly check from step 3.3 |
| The count costs more than expected | A real bill in step 1.3, and a spending limit on every key |
| An AI on the panel is switched off or replaced | A seat belongs to a company, and the history records each change |
| Phones are too slow for so many points of light | A real phone is measured in step 1.6, and small screens can show fewer |
| A complaint over Warcraft names | The map is original throughout, and the repository gets a new name before the preview |

## Log

| Date | Decision | Why |
|---|---|---|
| 2026-12-23 | Map the world that AIs make up | The owner chose it after four rounds of ideas. Searches turned up no other map like it. |
| 2026-12-23 | Two ways onto the map: claimed as real, or made up again and again | The best-known AI invention, Dr. Elara Voss, mostly turns up in stories. "An AI said it was real" would have left that character out. |
| 2026-12-23 | Drawings show only what the sources say | Otherwise we would be inventing things ourselves |
| 2026-12-23 | Count belief once in Phase 1, and every month from Phase 2 | The first island has to show the whole idea, and a trial tells us early whether the count works |
| 2026-12-23 | Test every AI with decoys, and keep the list encrypted | AIs often go along with whatever a question takes for granted, and public decoys would soon stop working |
| 2026-12-23 | A thing counts as believed only if it beats every decoy | Otherwise luck alone would give a thing nobody believes in a believer in about half of all counts |
| 2026-12-23 | "Real" means that it does what the AI said | An empty placeholder under an invented name would otherwise count as real |
| 2026-12-23 | Hold back one in ten things | It can't be added later, and it may show whether the map changes what AIs believe |
| 2026-12-23 | A static website in TypeScript, with every page readable as plain text | Cheap to run, easy to keep online, and open to everybody |
| 2026-12-28 | Use the shared cloud environment `open-source-dev` instead of a separate `twisting-nether-dev` | The account reached its limit of cloud environments, so projects now share them |
| 2026-12-28 | Allow only the sites these documents link to in `open-source-dev`, not the whole internet | Every project that uses the environment gets the same access |
