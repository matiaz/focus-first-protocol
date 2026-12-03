# Contributing

Thank you for helping improve the Focus First Protocol. Teams cite it by version, so changes are
made carefully and recorded in the [changelog](CHANGELOG.md).

## What we welcome most

1. **Evidence.** A study that supports, weakens or directly tests a rule. Primary sources only:
   the paper, the original essay, or the company's own announcement.
2. **Corrections.** A misquoted figure, a broken link, a claim that goes further than its source.
3. **Field reports.** You adopted the protocol: what changed, what broke, what you overrode, and why.
4. **Clarifications.** Wording that can be read two ways.
5. **Translations.** Translations live in a folder named after the language code (e.g. `es/`) and
   mirror the English file layout. The English text is normative. Open an issue before starting a
   new language, and update every translation when the English text changes.

## Proposing a rule change

Open an issue using the **Rule change** template before opening a pull request. A proposal needs:

- the rule it adds, changes or removes;
- the problem it solves, ideally from real use;
- the evidence, with links, rated honestly using the scale in
  [SPEC section 8](SPEC.md#8-evidence-ratings), or a clear argument if it is a design choice;
- the cost: what gets harder for the people following it.

Changes that make the protocol longer need a stronger case than changes that make it shorter.

## Writing style

- Plain English, short sentences, no jargon.
- In `SPEC.md`, use MUST, SHOULD and MAY (RFC 2119) only for rules.
- On rule pages, state limits honestly. If the evidence is indirect, say so.
- Do not use any claim from the "Claims we deliberately do not use" list in
  [docs/evidence.md](docs/evidence.md).

## Versioning

See [SPEC section 7](SPEC.md#7-versioning). Rule numbers are never reused. Every change that
affects meaning gets a changelog entry.
