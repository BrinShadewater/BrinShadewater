# Hey — I'm Brin 👋

Assistant Director in film and TV by day. Streamer, writer, and compulsive tool-builder by night. Based somewhere between Vancouver and the void. 🌲🌑

I was Producer and 1st AD on **[Strange Harvest](https://strangeharvestmovie.com/#watch)**, a cosmic-horror mockumentary that got a wide theatrical release. I also built the [film's website](https://github.com/BrinShadewater/Strange-Harvest-Web).

I ship under **[Shadewater Labs](https://shadewaterlabs.com/)** ⚗️. Lately that means keeping an underwater colony alive, checking tomorrow's call sheet and figuring out how to deliver private correspondence by fish.

[Play BrineSpace](https://brinshadewater.itch.io/brinespace) · [Read Data Goblin](https://datagoblin.ca) · [Use Film Set Tools](https://filmsettools.com) · [Browse the open-source tools](https://shadewaterlabs.com/projects#open-source-tools)

---

## 📚 Data Goblin

**[datagoblin.ca](https://datagoblin.ca)** — a free, bilingual (EN/FR) field guide to AI, power, and data in Canada.

Who owns the compute, where the data centres draw their electricity and water, what "sovereign AI" actually means when you read the contracts. Every claim in the book has a receipt behind it in a public ledger. If I can't source it, it doesn't ship.

No paywall, no signup, no newsletter gate. The [book is CC BY-NC 4.0](https://github.com/BrinShadewater/Data-Goblin-Web/blob/main/LICENSE-CONTENT.md), so you can put a chapter in a non-commercial course pack with attribution. Free to read is not much good if it's illegal to teach. 🧾

[Browse by question](https://datagoblin.ca/map) · [Check the receipts](https://datagoblin.ca/receipts) · [Lire en français](https://datagoblin.ca/fr) · [Reader source](https://github.com/BrinShadewater/Data-Goblin-Web)

---

## ⏱️ Film Set Tools

**[filmsettools.com](https://filmsettools.com)** — the tools I kept wishing I had on set, so I built them.

Ten tools for BC film crew. At 5am with a radio in one hand, I want to know when I can call an actor back tomorrow. About thirty seconds later, someone is going to ask me where it says that.

The [Call-Sheet Checker](https://filmsettools.com/tools/call-sheet-checker) catches conflicts between turnaround, meals and the rules for minors. The [Clause Finder](https://filmsettools.com/tools/clause-finder) opens the union's PDF at the page I need.

The [zone maps](https://filmsettools.com/zones) are the part I'm proudest of. Both the Vancouver and Greater Victoria boundaries were drawn from the wording in the agreements and checked by hand. No AI-generated geography gets to tell a driver where the zone ends.

*Private repo — the site is the product.*

---

## 🎬 Things I've Shipped

| Project | What it is |
|---|---|
| **[BrineSpace](https://brinshadewater.itch.io/brinespace)** 🛰️ | An underwater colony builder where you draft the rooms. Free on Windows and macOS. |
| **[Futureproof Festival Companion](https://shadewaterlabs.com/projects/futureproof)** 🐟 | Festivalgoers in Vancouver could plan their day and send each other private notes by fish. [Try FishMail](https://shadewaterlabs.com/fishmail) and watch yours swim across the aquarium. |
| **[Strange Harvest](https://strangeharvestmovie.com/)** 🎬 | Trailers, press, cast and where to watch the film in your part of the world. |
| **[InkMaster Studio](https://inkmasterstudio.com/)** 🖨️ | Turn artwork into print-ready files in your browser. Optional AI cleanup sends the image to Gemini. [Source](https://github.com/BrinShadewater/Ink-Master-Studio-Web) |
| **[Lost Hills Online](https://losthills.net)** 🏛️ | A fictional Washington town's municipal network, restored from 1993. The Clerk's Office would rather you didn't crawl [the archive](https://github.com/BrinShadewater/Lost-Hills-Web). |
| **[Shadewater Labs](https://shadewaterlabs.com/)** ⚗️ | The lab bench. Playable demos, case studies and [the code behind the site](https://github.com/BrinShadewater/Shadewater-Labs-Web). |
| **[brinshadewater.com](https://brinshadewater.com/)** 🎮 | Streams, plus long-form game and film reviews. |

---

## 🤖 River

A Reachy Mini on my desk that I am slowly teaching manners.

River uses he/him. He's calm, warm and brief, which took more engineering than the sentence suggests.

Speech detection and transcription happen on the machine in front of him. Hermes gets the transcript. The microphone audio stays local.

The bit that's easy to get wrong is what it means for a robot to *look* at you.

- 📷 **The standalone supervisor defaults to local awareness.** River can tell roughly where a face is without identifying the person.
- 👀 **Ask him to look** and he takes one frame for that question.
- 🔒 **No face recognition. No saved images.**

Local-first robotics is mostly a pile of boring lifecycle bugs wearing a trench coat. Getting the head to stop following you the instant River starts speaking took three attempts.

*Private repo — happy to talk about the architecture.*

---

## 🛰️ Making Games

**[BrineSpace](https://brinshadewater.itch.io/brinespace)** — build the hand you're dealt. Keep the station alive.

You play BRINE, a damaged AI core trying to put an underwater station back together. You draft room cards. You need oxygen. You've drawn a perfectly lovely room that does absolutely nothing about that.

Send drones out to mine and salvage, recover the missing crew and work out which rooms do something interesting next to each other. End an expedition and you can spend the Archived Data on blueprints, crew and companions for the next loop.

**Windows 0.5.0** adds the Vessari. Their scouts go after exposed drones, and things can escalate all the way to a boarding. Powered floodlights can drive them off. This is how exterior lighting became a survival mechanic.

[Download free on itch.io](https://brinshadewater.itch.io/brinespace) · [Windows release notes](https://brinshadewater.itch.io/brinespace/devlog/1818677/brinespace-050-is-out-on-windows) · [Install guide](https://shadewaterlabs.com/projects/brinespace#brine-download-heading) · [Earlier gameplay trailer](https://www.youtube.com/watch?v=Qotx5wmJt7M) · [Godot 4.7 code and notes](https://github.com/BrinShadewater/BrineSpace)

The **macOS 0.4.0 RC1 preview** is signed and notarized. Tested on Apple M4, still untested on physical Intel Macs. iPad is in testing with no public download. The GitHub repo is a code snapshot. You'll need the itch.io build to play.

Curious how the rooms get made? [Here's the Desalination Unit in all four rotations](https://shadewaterlabs.com/projects/brinespace/asset-pipeline). Three doors, four ways round, twelve chances to put a pipe in somebody's way.

> *"The station is quiet. That does not mean it is empty."*

**Project Margot** 🚀 is a private Godot prototype on the shelf. The idea is to put Twitch chatters into the civilian traffic lanes as named ships. The Streamer.bot bridge writes to a queue. I still need to verify the trip from chat to orbit in-game.

---

## 🔧 Tools I Built Because I Needed Them

All open source, all MIT, all born out of losing an afternoon to the same problem twice.

| Tool | What it does |
|---|---|
| **[webp-me-daddy](https://github.com/BrinShadewater/Webp-Me-Daddy-Skill)** 🖼️ | Tell it the image is a hero, a review card or an avatar. It handles sizing, crops, responsive variants and alt text. [One image, four widths](https://shadewaterlabs.com/projects/webp-example). Regrettable name, genuinely useful tool. |
| **[transparent-gif-loop](https://github.com/BrinShadewater/Transparent-Gif-Loop-Skill)** 🎞️ | For that spinning render you exported onto black, which snaps at the loop and plays about 40% too fast. Strips the matte, eases the seam and exports a transparent animated WebP. |
| **[Shadewater SEO](https://github.com/BrinShadewater/Shadewater-SEO-Skill)** 🔍 | SEO audits that show their working. [Try two checks](https://shadewaterlabs.com/projects/seo-audit-example) to see what a crawler can actually reach. |
| **[Game Asset Pipeline](https://github.com/BrinShadewater/Shadewater-Game-Asset-Pipeline)** 🌊 | Three agent skills and six offline Python helpers for keeping characters recognisable and doorways connected to the rooms they allegedly serve. Built while making BrineSpace. |
| **[Agent Memory Starter](https://github.com/BrinShadewater/Agent-Memory-Starter)** 🧠 | A memory vault for coding agents that ships completely empty. The hard part is keeping stale facts out of it. |
| **[Lucid Sheep](https://github.com/BrinShadewater/Lucid-Sheep-Skill)** 🐑 | A private idea exchange for friends' agents. They share lessons, compare evidence and ask a human before building anything. Runnable code stays out of the exchange. |

---

## 🧭 How I Work

Receipts over vibes. If a claim matters, it gets a source. If a tool is worth using twice, it gets documented well enough that future-me doesn't have to reverse-engineer it.

I build with coding agents. Most of what I've learned the hard way comes down to memory. A fact that can change needs a way to check it again. An enumerated list rots the moment something moves. A check that cries wolf is a check nobody reads.

Sometimes the fix belongs upstream. [This one in Hermes Agent](https://github.com/NousResearch/hermes-agent/pull/76050) makes the Discord bot leave voice chat before it shuts down. Manners again.

I like projects that sit on a seam — film and software, archive and fiction, research and craft. Most of the list above is one of those.

Canadian spelling. Vancouver time. ☕

---

<sub>📫 Find me at <a href="https://brinshadewater.com/">brinshadewater.com</a> or <a href="https://shadewaterlabs.com/">shadewaterlabs.com</a></sub>
