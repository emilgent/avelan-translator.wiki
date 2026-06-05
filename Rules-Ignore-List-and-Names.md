# Rules, Ignore List, and Names

This page documents the grammar rules configuration, the article ignore list, and the proper names list in `vocab.json`. These components define the morphological and syntactical logic applied by the translation engine during runtime.

## Grammar Rules Configuration (`vocab.rules`)

The configuration is structured as a JSON object containing specific prefixes, suffixes, and a mapping of trigger words.

| Key | Type | Description |
| :--- | :--- | :--- |
| `past_prefix` | `string` | The prefix attached to verbs when the "Past" (Vergangenheit) tense is detected. Default: `ba-` |
| `future_prefix` | `string` | The prefix attached to verbs when the "Future" (Zukunft) tense is detected. Default: `fi-` |
| `plural_suffix` | `string` | The suffix attached to nouns when the input token is identified as plural. Default: `-en` |
| `indicators` | `object` | A mapping of German trigger words to their respective tense categories. |

---

## Tense Indicators and Detection

The `indicators` object categorizes specific German words (auxiliary verbs, adverbs of time) into `past` and `future` buckets.

```json
"indicators": {
  "past":   ["gestern", "früher", "damals", "war", "hatte", "wurde"],
  "future": ["morgen", "bald", "werde", "wird", "werden", "wirst", "werdet"]
}
```

### Runtime Detection Logic

The function `detectTense(tokens)` iterates through the tokenized input:
- If a token matches a word in `vocab.rules.indicators.past`, the global `currentTense` is set to `"past"`.
- If it matches `future`, it is set to `"future"`.
- If no indicators are found, the state remains `"neutral"`.

---

## Morphological Transformation

The rules are applied during the `translateToken` pipeline when the translation direction is German to Avelan.

### Verb Conjugation (Tense)

When a word is identified as a verb via `verbSet`, the engine checks the `currentTense` variable:
- **Past:** Prepends `vocab.rules.past_prefix` (default: `ba-`) to the Avelan translation.
- **Future:** Prepends `vocab.rules.future_prefix` (default: `fi-`) to the Avelan translation.

### Noun Transformation (Pluralization)

The engine attempts to resolve plural German nouns by checking if the word ends with `"en"`, `"e"`, `"n"`, `"s"`, or `"er"`. If a base form is found in the `nounSet` after removing these suffixes, the engine appends `vocab.rules.plural_suffix` (default: `-en`) to the Avelan result.

### Configuration Data Flow

```mermaid
graph TD
    subgraph "JSON Storage (vocab.json)"
        RULES["vocab.rules"]
        IND["indicators"]
        PRE["past_prefix / future_prefix"]
        SUF["plural_suffix"]
    end

    subgraph "Runtime Initialization (index.html)"
        LOAD["loadVocab()"]
        GLOBAL["Global: vocab object"]
    end

    subgraph "Transformation Logic (index.html)"
        DT["detectTense()"]
        TT["translateToken()"]
    end

    RULES --> LOAD
    LOAD --> GLOBAL
    GLOBAL -- "scans indicators" --> DT
    GLOBAL -- "applies ba-/fi-" --> TT
    GLOBAL -- "applies -en" --> TT
    DT -- "sets currentTense" --> TT
```

---

## The Ignore List (`vocab.ignore`)

This category contains German articles and functional words such as "der", "die", "das", "ein", "eine", etc. During the translation process, if a token is found in the `ignoreSet`, it is discarded.

- **Implementation:** The `translateToken` function checks `ignoreSet.has(lower)`.
- **Side Effect:** Setting `skipNextWhitespace = true` ensures that the space following a removed article is also stripped to maintain sentence flow.

---

## The Names List (`vocab.names`)

A comprehensive list of over 300 international proper names. These names bypass translation entirely.

- **Implementation:** If a word exists in `nameSet`, it is returned exactly as written in the input, preserving its original casing.
- **Purpose:** Ensures names like "Anna", "Berlin", "Maria" are passed through unchanged rather than being looked up or fuzzy-matched.

---

## Implementation Mapping

```mermaid
graph LR
    subgraph "Natural Language Space"
        G_PAST["Gestern (Past)"]
        G_FUT["Morgen (Future)"]
        G_PLUR["Bücher (Plural)"]
    end

    subgraph "Code Entity Space (index.html)"
        V_RULES["vocab.rules"]
        F_DET["detectTense()"]
        F_TRANS["translateToken()"]
        S_TENSE["currentTense (state)"]
    end

    G_PAST -- "matched by" --> F_DET
    G_FUT -- "matched by" --> F_DET
    F_DET -- "updates" --> S_TENSE
    S_TENSE -- "influences" --> F_TRANS
    V_RULES -- "provides prefixes" --> F_TRANS
    G_PLUR -- "trigger -en suffix" --> F_TRANS
```

---

## Avelan Language Rules Summary

| German | Avelan | Rule |
| :--- | :--- | :--- |
| haben | hav | Basis-Verb |
| ba-haben | bahav | Vergangenheit |
| fi-haben | fihav | Zukunft |
| Hunde | hund-en | Plural |

### Tense Indicators

**Vergangenheit**: gestern, früher, damals, war, hatte, wurde
**Zukunft**: morgen, bald, werde, wird, werden, wirst, werdet

---

**See also:** [[Vocabulary Data]] · [[Dictionary Verbs and Nouns]] · [[German to Avelan Pipeline]]
