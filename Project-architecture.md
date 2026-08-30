# Project architecture

`narrative-combinator` creates modular stories by combining one opening, one middle, and one ending in a selected language. The result is evaluated with explainable heuristics and can be exported or reviewed in the quality dashboard.

```mermaid
flowchart LR
    Fragments["data/fragments.json\nmultilingual story fragments"] --> Loader["src/fragments.py\nload and validate fragments"]
    Loader --> Generator["src/generator.py\ncombine opening + middle + ending"]
    Generator --> Stories["Story combinations\n27 stories per language"]

    Stories --> Quality["src/quality.py and src/coherence.py\nheuristic quality analysis"]
    Stories --> Markov["src/markov.py\noptional candidate fragment generator"]
    Markov --> Fragments

    Quality --> Exports["src/export.py\nJSON and Markdown exports"]
    Quality --> Dashboard["src/dashboard.py\nself-contained HTML dashboard"]
    Reviews["data/reviews.json\neditorial status, reviewer, note, date"] --> Dashboard
    Stories --> Coverage["src/coverage.py\ntranslation and review coverage"]
    Coverage --> Dashboard

    CLI["main.py\nCLI commands"] --> Loader
    CLI --> Generator
    CLI --> Quality
    CLI --> Exports
    CLI --> Dashboard
```

## Main paths

| Area | Responsibility |
| --- | --- |
| `data/fragments.json` | Hand-written opening, middle, and ending fragments in English, French, and Spanish. |
| `src/generator.py` | Produces every valid three-part combination without mixing languages. |
| `src/quality.py` / `src/coherence.py` | Calculates an explainable quality score and its penalties. This is a signal for review, not a replacement for editorial judgment. |
| `data/reviews.json` / `src/reviews.py` | Stores human review status, reviewer, note, and review date. |
| `src/dashboard.py` | Renders the visual quality report: score summary, heatmap, distributions, keywords, reviews, and fragment insights. |
| `src/export.py` | Writes generated stories and scores to JSON and Markdown. |
| `main.py` | The command-line entry point. |

For implementation-level explanations of the two creation paths, see [Story-combination generator](Story-combination-generator) and [Markov-chain generator](Markov-chain-generator).

## Typical workflow

1. Edit or add fragments in `data/fragments.json`.
2. Generate and score a language with `python main.py score --language en`.
3. Open `python main.py dashboard --language en` to inspect combinations and priorities.
4. Record a human decision in `data/reviews.json`.
5. Export the approved material with `python main.py export --language en`.

## Quality model

The project combines two complementary sources of information:

- **Automated quality signals**: repeated keywords, tense conflicts, tonal clashes, length balance, and related statistics.
- **Editorial assessment**: approved, revise, or rejected status with a reviewer note. This is the final quality decision.

The dashboard turns both into an overview for choosing which fragments or story combinations to improve next.
