# Story-combination generator

`src/generator.py` is the project’s **composition engine**. It creates a story by selecting one complete opening, one complete middle, and one complete ending, then joining their text. It does not predict, rewrite, or invent words.

```mermaid
flowchart LR
    Fragments["Loaded fragments\nfor one selected language"] --> Openings["openings"]
    Fragments --> Middles["middles"]
    Fragments --> Endings["endings"]
    Openings --> Product["itertools.product()"]
    Middles --> Product
    Endings --> Product
    Product --> Build["build_full_text()\nopening + middle + ending"]
    Build --> Story["Story\nIDs, fragment IDs, text, language"]
```

## What it receives

Before the generator runs, `src/fragments.py:load_fragments()` loads `data/fragments.json` for exactly one language (`en`, `fr`, or `es`). It returns the fragments grouped by layer:

```python
{
    "opening": [Fragment(...), ...],
    "middle": [Fragment(...), ...],
    "ending": [Fragment(...), ...],
}
```

Each `Fragment` already contains its selected-language text and its stable ID, such as `O01`, `M02`, or `E03`.

## Building one story

`build_full_text(opening, middle, ending)` is deliberately simple:

```python
return f"{opening.text} {middle.text} {ending.text}"
```

For example:

```text
Opening: The morning arrived without ceremony.
Middle: A letter waited beneath the door.
Ending: By evening, the room felt different.
```

becomes:

```text
The morning arrived without ceremony. A letter waited beneath the door. By evening, the room felt different.
```

The original fragment text is preserved. The generator only adds the spaces between the three parts.

## Generating every combination

`generate_all_stories()` uses Python’s `itertools.product(openings, middles, endings)`. This produces the Cartesian product: every opening is paired with every middle and every ending.

With three fragments in each layer:

```text
3 openings × 3 middles × 3 endings = 27 stories
```

For each tuple `(o, m, e)`, the generator creates a `Story` containing:

| Field | Meaning |
| --- | --- |
| `id` | Stable sequence ID such as `S001`. |
| `opening_id` | Source opening ID, such as `O01`. |
| `middle_id` | Source middle ID, such as `M02`. |
| `ending_id` | Source ending ID, such as `E03`. |
| `full_text` | The three fragments joined in order. |
| `language` | The language requested at load time. |

Because the combinations are enumerated in a fixed order, running `generate_all_stories()` with unchanged data gives the same IDs and the same 27 stories every time.

## Generating one random story

`generate_random_story()` chooses one fragment independently from each layer with `random.choice()`:

```text
random opening + random middle + random ending
```

It then calculates that combination’s normal stable ID from the position of each chosen fragment. Random selection changes which story is returned, but a selected combination always has the same `Story` ID it would have received in the full 27-story list.

## Relationship to the Markov generator

This generator is different from `src/markov.py`:

| `src/generator.py` | `src/markov.py` |
| --- | --- |
| Joins complete, approved source fragments. | Samples one next word at a time from source-text transitions. |
| Produces the defined combinations. | Produces a draft candidate that may need substantial editing. |
| No text is invented. | New sequences of existing words can be formed. |
| Used for stories, scoring, exports, and dashboard data. | Used only by the optional `markov` CLI command. |

See [Markov-chain generator](Markov-chain-generator) for the word-level algorithm.
