This wiki is written for human developers and for LLM agents. This page lists
the machine-readable entry points, the fields of the status data, how to read
the verification statements on each page, and a reading order for an agent
that is going to work on the engine. No API key and no scripting are needed.

## Entry points

| Where | Content |
|---|---|
| `git clone https://github.com/DasSheep/reTS.wiki.git` | Every wiki page as a markdown file, named after the page. Start with `Home.md` and `_Sidebar.md`. |
| [/status.json](https://rets.dassheep.tech/status.json) | Machine-readable project status, below. |
| [/llms.txt](https://rets.dassheep.tech/llms.txt) | Index of the website's own pages (status, roadmap, FAQ, devblog). |

## `/status.json`

The same data that drives the [Status](https://rets.dassheep.tech/status) page,
generated from the project's tracker. Fields:

| Field | Type | Meaning |
|---|---|---|
| `asOf` | string (date) | When the data was generated. |
| `tsfs` | object | Progress of the Tiberian Sun and Firestorm port by tracked behaviour. |
| `tsfs.percent` | number | Share of in-scope behaviours that are ported. |
| `tsfs.ported` | number | Behaviours ported and traced to the original behaviour. |
| `tsfs.partial` | number | Behaviours cited but with a recorded gap. |
| `tsfs.inScope` | number | Behaviours the game needs; the denominator. |
| `framesMatched` | number | Frames of recorded original-game matches for which the engine's game checksum matches. |
| `milestones` | array | One entry per milestone, below. |
| `milestones[].id` | string | Milestone id, for example `M4`. |
| `milestones[].title` | string | Short name. |
| `milestones[].blurb` | string | One-line description. |
| `milestones[].state` | string | `open` or `done`. A milestone is done only when its comparisons with the original game match exactly. |
| `milestones[].percent` | number | Share of that milestone's behaviours that are ported. |
| `milestones[].retailChecks` | object | `{exact, total}`: comparisons with the original game that a tool verified exactly, out of those the milestone needs. |
| `milestones[].note` | string, optional | Set on a milestone that was done and is being checked again. |
| `milestones[].parts` | array, optional | `{id, title, blurb, state, percent, retailChecks}` for the stages of a milestone, such as `M5a` to `M5e`. |
| `milestones[].waitingOn` | array, optional | Prerequisites the milestone is blocked on. |
| `m4Items` | array | `{item, state}` for each piece of the playable Tiberian Sun and Firestorm milestone. |

Treat the numbers as counts of claims. "Ported" means the code says it
reproduces a behaviour; "retailChecks exact" is the stronger evidence. Do not
state a milestone is verified because it is ported.

## How pages state verification per game

Engine Reference pages open with a **version line** that says which games a
statement is confirmed for. Read it before relying on the page.

| Wording | Meaning |
|---|---|
| "Tiberian Sun and Firestorm: implemented in the engine" | The engine does what the page describes. |
| "compared with the original" or "pixel exact" or "checksum" | A direct comparison with the original game was made, and the page says what was compared. |
| "implemented ... (no comparison exists yet)" | Implemented, not compared. Do not assume it matches in every case. |
| "Red Alert 2 and Yuri's Revenge: confirmed" | The behaviour is known for those games. Whether the engine does it is said separately: "implemented", "partly implemented" or "not yet implemented". |
| "partly implemented" | The engine does some of what the page describes; the page names what is missing. |
| "not yet confirmed" | Nothing is assumed from similarity to another game. |

Tiberian Sun and Firestorm are separate profiles; so are Red Alert 2 and Yuri's
Revenge. Every page carries a "Last verified" date; a page whose date is older
than the engine changes it describes may be stale.

## Recommended reading order for an agent working on the engine

1. [Home](Home) and [Status](https://rets.dassheep.tech/status): what exists and what is open.
2. [Architecture overview](Architecture-overview): crate map and module layout.
3. [Code conventions](Code-conventions): determinism, citations, lint.
4. [Build from source](Build-from-source), [Running the game](Running-the-game) and [Testing](Testing): build, run and verify.
5. The [Engine Reference](Engine-Reference) page for the system you will change.
6. [Contributing](Contributing): evidence a change needs.
7. [The MCP capability gateway](MCP-gateway): inspect a loaded world, step it and read checksums instead of guessing.

Rules of thumb for agents: match the original game, including quirks; do not
introduce nondeterminism; cite the behaviour each change reproduces; never add
game assets or code from the original games; state what you did not verify.
