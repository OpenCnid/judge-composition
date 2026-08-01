# judge-composition

*Compose the panel for the question in front of you. There is no default cast.*

[![license](https://img.shields.io/badge/license-CC_BY_4.0-3b7ddd)](LICENSE.md)
![citations](https://img.shields.io/badge/unresolvable_citations-10-d97757)

A Claude Code skill for adjudicating a promotion candidate — a belief, a claim, a
record entry, an artifact — against novel content: a REPL state, a corpus, a
document set, a codebase.

> [!IMPORTANT]
> **Read this before relying on the skill.** `SKILL.md` cites a non-public design
> record roughly ten times, by section and by rule number. **Those citations do
> not resolve for anyone outside the originating repository.** The skill is
> published here as-is, unredacted, because the operational method is useful on
> its own — but where it says "rule 4" or points at a game record, an outside
> reader cannot check it, and should treat the surrounding claim as asserted
> rather than sourced. A redaction pass that restates the load-bearing substance
> portably is planned and has not been done.
>
> The house-internal README that shipped with the skill is preserved verbatim at
> [`docs/origin-readme.md`](docs/origin-readme.md); its links are dead here by
> the same token.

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
