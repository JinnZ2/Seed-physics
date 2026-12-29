# Rosetta link

**PROPOSED**, 2026-12-29. Written by Claude for the owner. No second model family has reviewed it.
Read at: this repo [`0614863`](https://github.com/JinnZ2/Seed-physics/commit/0614863f7ef8d19ea09d5aa8c0afec1dc22a3075), Rosetta-Shape-Core [`8306c18`](https://github.com/JinnZ2/Rosetta-Shape-Core/commit/8306c186277cc5a122bd1e5f2fe0946ccd21cd27).

[Rosetta-Shape-Core](https://github.com/JinnZ2/Rosetta-Shape-Core) already points to this repo. This page is the link back.

Rosetta-Shape-Core is the system of relations itself. [Geometric-to-Binary-Computational-Bridge](https://github.com/JinnZ2/Geometric-to-Binary-Computational-Bridge) explains how to run it with feedback and control. A shape there is what comes out of the relations. It is not a fixed box to sort things into, and the number of corners is not set in advance. (The owner's framing, 2026-12-29, recorded in Rosetta's [draft pull request 61](https://github.com/JinnZ2/Rosetta-Shape-Core/pull/61), not merged when this was written.)

## How the two connect

Both describe growth as a balance: energy available, against the cost of holding more structure. When there is enough, a system branches. When there is not, it keeps what it has. This repo works that out for a seed and its shells. Rosetta uses the same balance to decide how far to explore its graph of relations.

This is a coupling, not an arrow: a change on either side should be readable on the other.

| what they share | here | in Rosetta | carried by code today? |
|---|---|---|---|
| the growth balance | `seed_exploration.py`, `seed_expansion.py` | its own version, `src/rosetta_shape_core/_seed.py` | no. Two separate versions. OBSERVED |
| the seed constraints | the constraint text here | a copy, `atlas/remote/seed-physics/constraints.json`, read by `src/rosetta_shape_core/self_audit.py` | one way, by copied file. OBSERVED |
| neighbours of a thing | a hook in `constraint_agent.py` that returns an empty list | `discover` and `home_base`, used by Rosetta's own `constraint_agent.py` | no. PROPOSED, from the comment below |

## EXPLANATION GAP?

Growth reads as a switch with two positions, explore or expand, in both repos. The hooks left here describe something that listens: neighbours, what they press on, and a sensor state that changes with what is found.

PROPOSED reading: the idea is larger than either file shows. These are traces already in this repo, quoted as they stand and not filled in:

| where | commit | the words |
|---|---|---|
| `constraint_agent.py:283` | [`45dbfbe4`](https://github.com/JinnZ2/Seed-physics/commit/45dbfbe4), 2026-03-28 | `Fetch neighbors from external system (Rosetta, Mandala, etc.).` |
| `constraint_agent.py:237` | [`45dbfbe4`](https://github.com/JinnZ2/Seed-physics/commit/45dbfbe4), 2026-03-28 | `# Hook: compare imposed_constraint against discovered resonances/relationships` |
| `constraint_agent.py:293` | [`45dbfbe4`](https://github.com/JinnZ2/Seed-physics/commit/45dbfbe4), 2026-03-28 | `Override to integrate with Emotions-as-Sensors or similar.` |

## What does not line up today

- The constants differ: the branching constant is 0.5 in `seed_exploration.py` here and 1.5 in Rosetta's `_seed.py`. No file on either side says why. OBSERVED.
- Rosetta fixes six directions. That count belongs to the six-amplitude example. Rosetta's draft state-sensor page lists it among fixed counts that should not be read as a rule. OBSERVED.

Nothing above was corrected in either repo.

## Open (VOID)

- Which branching constant holds, and under what conditions.
- How growth looks between the two modes, as a rate and not a switch.
- Whether the connection stated here holds. That is for a reviewer from another model family, and then the owner.

No `.fieldlink.json` was changed or added. Rosetta's own count of one-way links reads those files, so it will still list this repo until one is.
