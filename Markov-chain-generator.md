# Markov-chain candidate generator

The `markov` command makes a **new candidate fragment** by learning word-to-word transitions from the existing fragments in one narrative layer. It is a lightweight drafting tool; it does not choose or publish a final fragment automatically.

```bash
python main.py markov --layer opening --language en
python main.py markov --layer middle --language fr --max-words 40
python main.py markov --layer ending --language es
```

## What the command uses

`main.py` loads `data/fragments.json` in the requested language, selects only the requested layer, and passes the text of those fragments to `train_on_layer()`.

```mermaid
flowchart LR
    Command["main.py markov\n--layer opening --language en"] --> Load["load_fragments()"]
    Load --> Layer["opening fragments\nin English only"]
    Layer --> Tokenize["tokenize()\nlowercase words"]
    Tokenize --> Chain["build_chain(order=1)\nword -> possible next words"]
    Chain --> Sample["generate_text()\nrandomly sample transitions"]
    Sample --> Candidate["candidate fragment\nfor human editing"]
```

The model is trained separately per layer and language. An English opening candidate is therefore trained only on English opening fragments; it never mixes French, Spanish, middle, or ending text into that training set.

## Step 1: Tokenization

`src/markov.py:tokenize()` lowercases the input and extracts word-like tokens with a Unicode-aware regular expression:

- punctuation is removed;
- digits and underscores are not tokens;
- accented words such as `lumière` are preserved;
- an apostrophe inside a word can be preserved, while surrounding apostrophes are removed.

For example:

```text
"La lumière était calme."  →  ["la", "lumière", "était", "calme"]
```

This simplification is intentional: the chain learns word order, not sentence punctuation or formatting.

## Step 2: Building the transition table

The default is a **first-order** chain (`order=1`). Each state is one word and its value is the list of words that followed it in the training text.

Given:

```text
the cat sat on the mat
```

the transition table contains:

| Current word | Possible next word |
| --- | --- |
| `the` | `cat`, `mat` |
| `cat` | `sat` |
| `sat` | `on` |
| `on` | `the` |

Repeated transitions are kept as repeated entries. That gives common transitions a higher chance of being selected. For example, if `the → light` occurs twice and `the → room` occurs once, a random choice from the stored list selects `light` about twice as often as `room`.

The implementation supports a higher order such as `order=2`, where a two-word state predicts the next word. The CLI currently uses the default order of one word.

## How the next word is "predicted"

The word *prediction* here means a lookup plus random weighted choice. It is not semantic understanding and there is no trained neural network, embedding, or hidden model.

For the current state, the implementation effectively does:

```python
nexts = chain.get(current_state)
next_word = random.choice(nexts)
```

For example, if training produced this internal list:

```python
chain[("the",)] = ["cat", "light", "light"]
```

then the observed counts are:

| Transition | Count | Probability selected |
| --- | ---: | ---: |
| `the → cat` | 1 | 1/3 (33.3%) |
| `the → light` | 2 | 2/3 (66.7%) |

The probability is simply:

```text
count(current word → candidate word)
─────────────────────────────────────
total transitions recorded for current word
```

After choosing `light`, the generator changes state to `light` and repeats the same lookup. If no transition starts with the current word, generation stops early. This is why the output is locally based on observed word order but cannot ensure global meaning or a complete narrative.

With `order=2`, the lookup uses the last two words instead:

```python
chain[("the", "cat")] = ["sat"]
```

That adds a little context, but the project’s small training corpus means two-word states are more likely to have no continuation.

## Step 3: Generating a candidate

`generate_text()` performs this process:

1. Choose a random starting state from the chain.
2. Add the starting word to the output.
3. Look up the possible next words for the current state.
4. Choose one at random and repeat until `--max-words` is reached, or there is no valid next transition.
5. Capitalize the first word and append a final period if needed.

The function also supports a `seed_word` parameter in Python code. It tries to start from a matching word; when there is no matching state, it safely falls back to a random start. The command-line interface does not currently expose `seed_word`.

## Why output changes between runs

Sampling is random, so the same command can produce different candidates. The implementation accepts an optional `random.Random` instance for reproducible automated tests or future tooling, but the CLI intentionally uses normal random sampling.

## Important limitations

- The training corpus is very small: only the existing hand-written fragments in the selected layer are used.
- A first-order model sees only one preceding word, so it cannot reliably preserve long-range meaning, character facts, tense, or narrative intent.
- It removes original punctuation and sentence boundaries, then adds only a final period.
- It can repeat phrases or stop abruptly when it reaches a word with no recorded successor.
- It is not an LLM and does not call any external service or API.

## Editorial use

Treat each result as raw material:

1. Check it has an appropriate voice for its layer and language.
2. Edit for grammar, sense, rhythm, and narrative compatibility.
3. Add an accepted fragment manually to `data/fragments.json` only after review.
4. Regenerate and inspect the quality dashboard to see how the new fragment changes story combinations.

The automated quality score can help prioritize review, but the editorial status remains the final decision.
