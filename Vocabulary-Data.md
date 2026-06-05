# Vocabulary Data

The `vocab.json` file serves as the centralized linguistic database for the Avelan translator. It contains the complete lexicon, grammatical transformation rules, and metadata required to map German semantics and syntax into the Avelan language. This file is fetched at runtime by `loadVocab()` and processed into optimized lookup structures to enable real-time translation and fuzzy matching.

## High-Level Structure

The database is structured into six primary functional categories that dictate how the `translateToken()` pipeline handles different word types.

| Key | Type | Purpose |
| :--- | :--- | :--- |
| `ignore` | Array | List of German articles and particles to be filtered out. |
| `names` | Array | Proper nouns that should bypass translation and remain unchanged. |
| `rules` | Object | Configuration for tense prefixes, plural suffixes, and tense-trigger words. |
| `verbs` | Array/Object | Mappings for German verbs (subject to tense prefixing). |
| `nouns` | Array/Object | Mappings for German nouns (subject to plural suffixing). |
| `dictionary` | Object | General-purpose lookup table for all other parts of speech. |

---

## Data Flow and Code Association

The following diagram illustrates how the JSON schema maps to the internal logic of the [[Translation Engine]].

```mermaid
graph TD
    subgraph "vocab.json (Data Space)"
        V_IGNORE["ignore"]
        V_RULES["rules"]
        V_VERBS["verbs"]
        V_NOUNS["nouns"]
        V_DICT["dictionary"]
    end

    subgraph "index.html (Entity Space)"
        E_IGNORE_SET["ignoreSet (Set)"]
        E_TENSE_DET["detectTense()"]
        E_TRANS_TOK["translateToken()"]
        E_BUILD_IDX["buildIndexes()"]
        E_FUZZY["fuzzyMatch()"]
    end

    V_IGNORE --> E_BUILD_IDX
    E_BUILD_IDX --> E_IGNORE_SET
    E_IGNORE_SET --> E_TRANS_TOK

    V_RULES --> E_TENSE_DET
    V_RULES --> E_TRANS_TOK

    V_VERBS --> E_BUILD_IDX
    V_NOUNS --> E_BUILD_IDX
    V_DICT --> E_BUILD_IDX

    E_BUILD_IDX --> E_FUZZY
    E_BUILD_IDX --> E_TRANS_TOK
```

---

## Core Components

### Schema and Data Categories

The database uses a mix of arrays (for sets like `names` and `ignore`) and key-value objects (for the `dictionary`). During the initialization phase, `buildIndexes()` transforms these static definitions into high-performance `Set` and `Map` objects. This allows the engine to perform O(1) lookups during the translation of each token.

For details on specific keys and their formats, see **[[Dictionary Verbs and Nouns]]**.

### Grammar Rules Configuration

The `rules` object defines the morphological identity of Avelan. It specifies the `past_prefix` (`ba-`) and `future_prefix` (`fi-`) applied to verbs, as well as the `plural_suffix` (`-en`) applied to nouns. Additionally, it contains the `indicators` list used by `detectTense()` to scan the input text for temporal triggers like "gestern" or "werden".

For details on morphological application, see **[[Rules Ignore List and Names]]**.

---

## Runtime Consumption

When the application starts, it follows this sequence to consume `vocab.json`:

1. **Fetch**: `loadVocab()` retrieves the file via the Fetch API.
2. **Index**: `buildIndexes()` iterates through the categories. It populates `verbSet`, `nameSet`, and `ignoreSet`, and creates a `lowerToKey` map to handle case-insensitive lookups.
3. **Reverse Mapping**: To support Avelan → German translation, the engine constructs a `reverseDict` by swapping the keys and values found in the `dictionary`, `verbs`, and `nouns` sections.

### Initialization Sequence

```mermaid
sequenceDiagram
    participant B as Browser
    participant V as vocab.json
    participant L as loadVocab()
    participant I as buildIndexes()
    participant G as Global State

    B->>L: DOMContentLoaded
    L->>V: fetch()
    V-->>L: JSON Data
    L->>I: process(data)
    I->>G: populate verbSet
    I->>G: populate ignoreSet
    I->>G: populate lowerToKey
    I->>G: populate reverseDict
    I-->>L: Done
    L->>B: Enable Translate Button
```

---

**See also:** [[Dictionary Verbs and Nouns]] · [[Rules Ignore List and Names]] · [[Initialization and Data Loading]]
