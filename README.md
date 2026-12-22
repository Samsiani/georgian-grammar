# Georgian Grammar Skill

A skill that helps Claude and other AI assistants write, correct, translate and explain **Georgian (ქართული)** accurately.

It holds **128 numbered rules** in 15 reference files. They cover case marking by tense series, verb agreement and inversion, declension with stem changes, numerals and dates, postpositions, negation, reported speech, punctuation, polite register, calques, and translation fidelity. Each rule has an ID, a tag (`[norm]`, `[convention]` or `[style]`), correct and incorrect examples, and its source.

ქართული ვერსია: [README.ka.md](README.ka.md)

## What it does

| Mode | What happens |
|---|---|
| **Write** | Drafts Georgian in Georgian sentence structure, then checks it against the core rules before answering. |
| **Correct** | Makes minimal edits that fix only real rule violations, and lists each change with its rule ID. Correct text is left alone. |
| **Explain** | Answers grammar questions from the rules. For multiple-choice questions it checks every option. |
| **Translate** | Keeps who did what, direction, causation, certainty, conditions, evidentiality, and whose words are reported. |

## How to get it

The [latest release](https://github.com/Samsiani/georgian-grammar/releases/latest) has the packaged skill and the steps for adding it to Claude Code and the Claude apps.

## Structure

```
skills/georgian-grammar/
  SKILL.md               modes, 12 core checks, reference map
  references/            15 rule files (01-spelling … 15-common-errors)
evals/cases.md           25 test cases: corrections, clean texts, writing tasks
```

## Testing

`evals/cases.md` has 18 texts with errors, 4 correct texts that must come back unchanged, and 3 writing or explanation tasks. Run them with and without the skill and compare. A native speaker should review the expected answers before relying on them.

## Sources and credits

The rules are restated in our own words. No source text is copied, and the source books are not included. Main sources:

- **ირბახი program textbooks** (Ministry of Education and Science of Georgia, 2016):
  - K. Gabunia, *ქართული ენის გრამატიკის ზოგადი კურსი*;
  - R. Zekalashvili, *ქართული ენის გრამატიკის მოკლე კურსი*;
  - N. Davitashvili, *შემსწავლელის გრამატიკა, ნაწილი I*.
- **A. Arabuli**, *ქართული მეტყველების კულტურა* (2008): the writing norms, used through G. Zhgamadze's CC BY 4.0 restatement.
- **G. Zhgamadze**, [georgian-grammar-skill](https://github.com/guramzhgamadze/georgian-grammar-skill) (CC BY 4.0).
- **BTU**, [*Georgian Grammar for Artificial Intelligence — Stage 1*](https://github.com/BTU-Business-and-Technology-University/georgian-grammar-for-ai) (CC BY 4.0): the error taxonomy.
- **L. Ildani**, [georgian-grammar-codex-skill](https://github.com/levan-ildani/georgian-grammar-codex-skill) (Apache-2.0): workflow ideas.

Full attribution and the list of changes are in [NOTICE.md](NOTICE.md).

## Contributing

Corrections from native speakers and linguists are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md). Open an issue or a pull request that names:
- the rule ID;
- the wrong and right forms;
- a source.

Keep rule IDs unique, tag every rule, and restate sources in your own words.

## License

[CC BY 4.0](LICENSE).
