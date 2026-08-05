# judge-composition

> [!IMPORTANT]
> **This repository has moved into [OpenCnid/dovetail](https://github.com/OpenCnid/dovetail).**
>
> `judge-composition` is now one of nine skills in that pack, at
> [`skills/judge-composition/`](https://github.com/OpenCnid/dovetail/tree/main/skills/judge-composition).
> Install the whole pack with a plain clone — there are no submodules:
>
> ```bash
> git clone https://github.com/OpenCnid/dovetail.git
> cd dovetail && bash scripts/install.sh
> ```
>
> The eight skills were separate repositories while each was developed on its
> own. They are used together, so they are now maintained together; keeping them
> apart cost a pin-bumping step before every change and bought nothing a reader
> could see. This repository is archived and read-only. Its history is the record
> of how this skill got here, and `docs/provenance.md` in dovetail names the
> commit its content arrived at.


*Compose the panel for the question in front of you. There is no default cast.*

[![license](https://img.shields.io/badge/license-CC_BY_4.0-3b7ddd)](LICENSE.md)
![records](https://img.shields.io/badge/cited_records_mirrored-13-2ea44f)
![source](https://img.shields.io/badge/source_record-public-58a6ff)

A Claude Code skill for adjudicating a promotion candidate — a belief, a claim, a
record entry, an artifact — against novel content: a REPL state, a corpus, a
document set, a codebase.

> [!NOTE]
> **Every record this skill cites travels with it.** `SKILL.md` cites a design
> record by section and by rule number roughly a dozen times. All thirteen of
> those records are mirrored byte-for-byte in
> [`skills/judge-composition/references/`](skills/judge-composition/references/),
> so a rule cited by number resolves with nothing else installed.
>
> **Read by the section a citation names, not whole.** The mirrors run to ~347 KB
> together, and §6 is a section rather than a file. Provenance, hashes and the
> read idiom are in
> [`references/README.md`](skills/judge-composition/references/README.md).
>
> **This repository is canonical** for the skill and for the mirrored records.
>
> *Corrected 2026-08-01.* An earlier version of this README said the originating
> repository was canonical, that the mirrors here were derived, and that on any
> drift the source won and the mirror was regenerated. **That is now inverted.**
> The originating repository is deprecated and will be archived or deleted; an
> authority that is scheduled to stop existing cannot settle a reading, and a
> mirror that defers to it would lose its warrant the day it went away.
>
> The mirrors were verified byte-for-byte against that repository at the pinned
> commit before the inversion was made, so what is canonical here is exactly what
> was canonical there — the authority moved, the bytes did not. The originating
> repository keeps the credit as provenance and holds no authority over these
> records.

> [!NOTE]
> **The registries gap — narrowed and explained, 2026-08-01.**
>
> An earlier version of this README warned that the composition schema selects
> qualified parameters from four registries and that **no enumeration ships
> anywhere in this repository**, with exactly two concrete parameter names
> appearing across the thirteen mirrored records. **That count was correct** and
> still is; what was missing was the reason and the remainder.
>
> The originating repository was searched before it went away. **No enumeration
> was ever written there either** — and its own audit records why: the four plane
> names are "a prefix convention inside an unvalidated string," never extracted,
> compared, or gated on. So this was never a gap in the mirroring; it is a gap in
> the design, and it was already recorded upstream as an open decision.
>
> What *did* exist is now preserved: a fourteen-parameter, role-partitioned
> working set with each drawback class mapped to the parameter that licenses it,
> recovered from the reference implementation and mirrored byte-for-byte. See
> [`references/registry-parameters.md`](skills/judge-composition/references/registry-parameters.md).
>
> **The prescription is unchanged**, because a working set is not a registry:
> compose the seats from the four invariant roles, reuse the exact strings where
> one genuinely fits, state plainly when you coin a new one, and **do not treat
> the four plane names as gates** — nothing ever validated them.

An earlier version of this repository shipped the skill with those citations
unresolvable and said so. They resolve now, and the caveat has been replaced
rather than quietly deleted — the pattern came from an upstream commit titled
*"Skills carry the records they cite."*

The house-internal README that originally shipped beside the skill is preserved
at [`docs/origin-readme.md`](docs/origin-readme.md). **Its relative links point
into the originating repository's tree and resolve from nowhere** — that
repository is deprecated, so treat those links as a historical record of where
the records sat, not as addresses to follow. The records they name are the same
ones mirrored in `references/`, which is where to read them.

## The four roles are invariant. The judges are not.

This is the distinction the method exists to hold, and the one that is easiest
to get wrong.

**Invariant — four roles**, because each buys a blindness the others lack:

| role | what it is for |
|---|---|
| **grounding** | is the claim anchored in something checkable? |
| **coherence** | does it hold together with what is already established? |
| **corroboration** | does independent evidence bear on it? |
| **audit** | did the other three actually do their jobs? |

The audit seat's failure taxonomy is invariant too: *how judges fail does not
depend on what they judge.*

**Not invariant — the judges filling those roles.** Registry selections and
aspects, orientations, evidence channels, belief-facing taxonomies (defined
fresh and closed before judging), and the judges' names all compose per context.
The driving question sets registry access.

> **There is no default cast.** A judge is a special case composed from the
> semantic space of the facts and beliefs at hand, by meta-prompting from
> primitives.

The same four-role skeleton has produced water-chemistry, comedy, and
methodology panels by swapping only selections, orientations, and taxonomies.

## The failure that produced the rule

A session authored four judge rubrics and registered them as a **standing
roster** — without reading the governing record and without invoking this skill.
Both were available. The resulting artifact asserted a default cast of four
standing judges, which is precisely what the record forbids by closing
belief-facing taxonomies per composition. It was rolled back the same session.

A standing roster is the tempting shape. It is also the one that stops the panel
from being about the question.

## Use it when

Someone asks to judge, vet, adjudicate, or promote a claim; mentions judge
panels, promotion candidates, belief-to-fact promotion, or a reconciliation
record; or wants an impartial evaluation of content **they wrote themselves** —
the self-invested-claimant case this hardens against.

## Install

```bash
git clone https://github.com/OpenCnid/judge-composition.git
mkdir -p ~/.claude/skills
cp -r judge-composition/skills/judge-composition ~/.claude/skills/
```

On Windows, in PowerShell:

```powershell
git clone https://github.com/OpenCnid/judge-composition.git
New-Item -ItemType Directory -Force ~/.claude/skills
Copy-Item -Recurse -Force judge-composition/skills/judge-composition ~/.claude/skills/
```

> [!WARNING]
> **The directory-creating line is load-bearing. Do not drop it as noise.** If
> `~/.claude` exists but `~/.claude/skills/` does not — the state of anyone who
> has never installed a skill — `cp` reads the trailing path as a *rename
> target*. You get `~/.claude/skills/SKILL.md` and a bare
> `~/.claude/skills/references/` with no `judge-composition/` directory between
> them. The skill never loads, and nothing says why: exit code 0, no output, no
> error. `Copy-Item` fails the same way, and its `-Force` is what keeps a second
> run — the upgrade path — from erroring outright with *an item with the
> specified name already exists*.

If `CLAUDE_CONFIG_DIR` is set it replaces `~/.claude`, so install into
`$CLAUDE_CONFIG_DIR/skills` rather than `~/.claude/skills`.

Or install it with the rest of the stack:
[OpenCnid/dovetail](https://github.com/OpenCnid/dovetail).

## House note

A session that authors judge prompt bytes invokes
[`prompt-engineering`](https://github.com/OpenCnid/prompt-engineering) **and**
[`hypershot-protocol`](https://github.com/OpenCnid/hypershot-protocol) first, and
authors against them. The clean-context principle here is generalized to testing
any LLM-assisted feature by
[`self-play`](https://github.com/OpenCnid/self-play).

## License

Prose and skill: [CC BY 4.0](LICENSE.md) © OpenCnid Labs.
