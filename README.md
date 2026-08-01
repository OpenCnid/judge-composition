# judge-composition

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
> [`.claude/skills/judge-composition/references/`](.claude/skills/judge-composition/references/),
> so a rule cited by number resolves with nothing else installed.
>
> **Read by the section a citation names, not whole.** The mirrors run to ~347 KB
> together, and §6 is a section rather than a file. Provenance, hashes and the
> read idiom are in
> [`references/README.md`](.claude/skills/judge-composition/references/README.md).
>
> The originating record is also public, at
> [OpenCnid/trellis](https://github.com/OpenCnid/trellis) under
> `docs/product/epistemic-support/`. **That repository is canonical**; the
> mirrors here are derived, and on any drift the source wins and the mirror is
> regenerated.

> [!WARNING]
> **One gap the mirrors do not close.** The composition schema selects qualified
> parameters from four registries — Emotional, Logical, Sensorial, Ethical — and
> **no enumeration of those registries ships anywhere in this repository.**
> Across all thirteen mirrored records, exactly two concrete parameter names
> appear (`logical.falsification/cited` and `logical.falsification/independent`),
> both as illustrations rather than as a listing.
>
> So a reader can now check every rule the skill cites by number, and still
> cannot fill the schema's `select:` field from these bytes. The honest move when
> you hit that is the one the skill itself would prescribe: compose the seats
> from the four invariant roles, state that the panel is uncomposed against the
> registries, and **do not invent parameter names to fill a field you cannot
> check.**

An earlier version of this repository shipped the skill with those citations
unresolvable and said so. They resolve now, and the caveat has been replaced
rather than quietly deleted — the fix was upstream all along, in a Trellis commit
titled *"Skills carry the records they cite."*

The house-internal README that originally shipped beside the skill is preserved
at [`docs/origin-readme.md`](docs/origin-readme.md). Its relative links point
into the Trellis tree and do not resolve from here; the records they name are the
same ones mirrored in `references/`.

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
cp -r judge-composition/.claude/skills/judge-composition ~/.claude/skills/
```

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
