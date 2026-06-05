# German to Avelan Pipeline

This page documents the forward translation pipeline — from German input to Avelan output. The pipeline consists of three major phases: tokenization, tense detection, and per-token resolution with morphological transformation.

## Tokenization (LETTER_RE)

The system employs a regular expression-based tokenizer to split the input text into a stream of tokens. This approach ensures that words are isolated from punctuation and whitespace while preserving the original structure for reconstruction.

### Implementation

The tokenizer uses the constant `LETTER_RE`, defined as `/[A-Za-zÄÖÜäöüß]+/g`. This regex targets sequences of alphabetic characters, including German umlauts and the Eszett (`ß`).

The `translate()` function executes the tokenization process:

1. It initializes an array to hold the tokens.
2. It uses `String.prototype.split()` with the `LETTER_RE` wrapped in capturing parentheses.
3. This specific split method returns an array containing both the matched words (alphabetic) and the non-matched delimiters (punctuation, spaces, line breaks).

### Token Stream Example

| Input | Token Type | Value |
| :--- | :--- | :--- |
| "Hallo," | Word | `Hallo` |
| | Non-word | `,` |
| " Welt!" | Non-word | ` ` |
| | Word | `Welt` |
| | Non-word | `!` |

---

## Tense Detection

Before individual words are translated, the system scans the entire token stream to identify "tense indicators." These are specific German words that signal whether the sentence describes the past, present, or future.

### The `detectTense()` Function

The `detectTense(tokens)` function iterates through the tokenized input and compares each word against a pre-defined list of indicator words.

1. **Indicator Lookup**: It references `vocab.rules.indicators`, which contains two arrays: `past` (e.g., "gestern", "war") and `future` (e.g., "morgen", "werde").
2. **State Determination**:
   - If a word from the `past` list is found, the global `currentTense` is set to `"Vergangenheit"`.
   - If a word from the `future` list is found, the global `currentTense` is set to `"Zukunft"`.
   - If no indicators are found, the state remains `"neutral"`.

### Global Tense State

The detected tense is stored in the global variable `currentTense`. This state persists for the duration of a single translation run and dictates which prefix (from `vocab.rules.past_prefix` or `vocab.rules.future_prefix`) will be prepended to verbs during the resolution phase.

### Tense Detection Logic Flow

```mermaid
graph TD
    subgraph "Natural Language Space"
        Input["'Ich werde morgen kommen'"]
    end

    subgraph "Code Entity Space"
        direction TB
        T["translate()"]
        RE["LETTER_RE"]
        DT["detectTense()"]
        VI["vocab.rules.indicators"]
        CT["currentTense (Global State)"]
    end

    Input --> T
    T -->|1. Split| RE
    RE -->|2. Tokens| DT
    DT -->|3. Compare| VI
    VI -->|4. Match 'morgen'| DT
    DT -->|5. Update| CT
    CT -.->|6. Affects| TP["translateToken()"]
```

---

## Token Resolution (`translateToken`)

The function `translateToken(token, index, tokens)` processes each word using the following priority sequence:

### Resolution Steps

1. **Article Filtering**: The token is checked against the `ignoreSet`. If it is a German article (e.g., "der", "die", "das"), the function returns an empty string and sets `skipNextWhitespace = true` to prevent double-spacing in the output.

2. **Proper Name Preservation**: If the token exists in `nameSet`, it is returned unchanged to preserve names like "Anna" or "Berlin".

3. **Verb Resolution**:
   - The system checks if the token is a verb via `verbSet`.
   - If a match is found, it applies the global `currentTense`.
   - Prefixes defined in `vocab.rules` (`ba-` for past, `fi-` for future) are prepended to the Avelan translation.

4. **Noun Resolution**:
   - The system checks if the token is a noun via `nounSet`.
   - If the German token is plural (determined by a simple `-en` or `-e` suffix check), the Avelan `plural_suffix` (also `-en`) is appended to the result.

5. **General Dictionary Lookup**: If no specific category matches, it falls back to the general `dictionary`.

6. **Fuzzy Match Fallback**: If the word is still not found, `findBestMatch(token)` is called to attempt typo correction (see [[Fuzzy Matching and Typo Tolerance]]).

### German Resolution Flow

```mermaid
graph TD
    Input["Token (String)"] --> IgnoreCheck{"ignoreSet.has()?"}
    IgnoreCheck -- "Yes" --> Skip["Return '' & skipNextWhitespace"]
    IgnoreCheck -- "No" --> NameCheck{"nameSet.has()?"}

    NameCheck -- "Yes" --> ReturnRaw["Return Original Token"]
    NameCheck -- "No" --> VerbCheck{"verbSet.has()?"}

    VerbCheck -- "Yes" --> TenseLogic["Apply ba-/fi- Prefixes"]
    TenseLogic --> ReturnTrans["Return Translated Token"]

    VerbCheck -- "No" --> NounCheck{"nounSet.has()?"}
    NounCheck -- "Yes" --> PluralLogic["Apply -en Suffix if Plural"]
    PluralLogic --> ReturnTrans

    NounCheck -- "No" --> DictCheck{"lowerToKey.has()?"}
    DictCheck -- "Yes" --> ReturnTrans

    DictCheck -- "No" --> Fuzzy["findBestMatch()"]
    Fuzzy --> ReturnTrans
```

### Morphological Rules

The pipeline retrieves transformation strings from the `vocab.rules` object:

- **Past**: `ba-` prefix applied if `currentTense === 'past'`
- **Future**: `fi-` prefix applied if `currentTense === 'future'`
- **Plural**: `-en` suffix applied if the German noun ends in `n` or `e`

For details on the rules configuration, see **[[Rules Ignore List and Names]]**.

---

## UI Feedback

After translation completes:

1. The `updateTenseBadge()` function is called to update the visual "Tense Badge" and panel glow based on the value of `currentTense`.
2. A `showToast()` notification confirms the translation is complete.

### System Association: UI and Logic

```mermaid
graph LR
    subgraph "UI (index.html)"
        Badge["div.tense-badge"]
        Panel["div.panel"]
    end

    subgraph "Engine (index.html)"
        State["currentTense"]
        Detector["detectTense()"]
        Updater["updateTenseBadge()"]
    end

    Detector -->|Sets Value| State
    State -->|Read by| Updater
    Updater -->|Toggle CSS class| Badge
    Updater -->|Apply Glow| Panel
```

---

**See also:** [[Translation Engine]] · [[Avelan to German Reverse Pipeline]] · [[Rules Ignore List and Names]] · [[Fuzzy Matching and Typo Tolerance]]
