# Translation Engine

The **Translation Engine** is the core JavaScript logic embedded within `index.html` that facilitates the bidirectional transformation between German and Avelan. It operates as a stateless pipeline: taking raw string input, decomposing it into tokens, applying grammatical transformations based on detected tense, and reassembling the output.

The engine relies on a pre-processed version of `vocab.json`, which is indexed into specialized lookup structures at runtime to ensure high-performance translation and fuzzy matching.

## High-Level Architecture

The pipeline follows a sequential flow from the user's input to the final rendered output. The system transitions from a "Natural Language Space" (raw strings) into a "Code Entity Space" (indexed sets and maps) to perform the translation.

### Translation Pipeline Flow

```mermaid
graph TD
    subgraph "Natural Language Space"
        A["Input Text (textarea)"]
    end

    subgraph "Code Entity Space"
        B["LETTER_RE (Tokenizer)"]
        C["detectTense()"]
        D["translateToken() / translateTokenReverse()"]
        E["fuzzyMatch() (Fallback)"]
    end

    A --> B
    B --> C
    C --> D
    D -- "If no match" --> E
    E --> F["Output Assembly"]
    D -- "Match found" --> F
    F --> G["Output Text (textarea)"]

    style B stroke-dasharray: 5 5
    style C stroke-dasharray: 5 5
    style D stroke-dasharray: 5 5
```

---

## Core Sub-systems

### 1. Initialization and Vocabulary Loading

Before translation can occur, the engine must boot. The `loadVocab()` function fetches the external database, while `buildIndexes()` transforms the flat JSON into optimized runtime structures like `verbSet`, `nameSet`, and `lowerToKey`. This stage also populates the UI legend via `buildLegend()`.

For details, see **[[Initialization and Data Loading]]**.

### 2. Tokenization and Tense Detection

The engine uses a regular expression, `LETTER_RE`, to split input into a stream of tokens. This stream is analyzed by `detectTense()`, which searches for trigger words (e.g., "gestern", "werde") defined in `vocab.rules.indicators`. The detected tense (Past, Future, or Neutral) globally influences how verbs are transformed later in the pipeline.

For details, see **[[German to Avelan Pipeline]]**.

### 3. Token Resolution Pipeline

This is the logic center where individual words are mapped to their counterparts.

- **German → Avelan:** Uses `translateToken()`. It handles article filtering via `ignoreSet`, proper-name preservation via `nameSet`, and morphological transformations (adding `ba-`/`fi-` prefixes to verbs or `-en` suffixes to nouns).
- **Avelan → German:** Uses `translateTokenReverse()`. It utilizes `reverseDict` and `reverseLemmaDict` to strip Avelan morphology and return the German base form.

For details, see **[[German to Avelan Pipeline]]** and **[[Avelan to German Reverse Pipeline]]**.

### 4. Fuzzy Matching

When a token is not found in the primary indexes, the engine invokes the `fuzzyMatch()` subsystem. This system uses `editsOne()` and `editsTwo()` to generate potential corrections within a Levenshtein distance of 2. It ranks candidates based on string length similarity and frequency (via `lowerRank`) to provide the most likely intended word.

For details, see **[[Fuzzy Matching and Typo Tolerance]]**.

---

## Data Mapping: Code Entities to Logic

```mermaid
graph LR
    subgraph "Runtime Indexes"
        V["verbSet (Set)"]
        N["nameSet (Set)"]
        I["ignoreSet (Set)"]
        R["reverseDict (Map)"]
    end

    subgraph "Translation Functions"
        TT["translateToken()"]
        TTR["translateTokenReverse()"]
    end

    I -->|Filter Articles| TT
    N -->|Pass-through| TT
    V -->|Apply Prefixes| TT
    R -->|Lookup| TTR

    subgraph "Global State"
        GS["currentTense"]
        GD["isReverse (Boolean)"]
    end

    GS -.-> TT
    GD -.-> TT
    GD -.-> TTR
```

## Summary Table of Key Functions

| Function | Purpose |
| :--- | :--- |
| `translate()` | Orchestrator: handles UI state, calls tokenizer, and joins results. |
| `detectTense()` | Scans tokens to set the global `currentTense` variable. |
| `translateToken()` | Main logic for German to Avelan conversion. |
| `translateTokenReverse()` | Main logic for Avelan to German conversion. |
| `fuzzyMatch()` | Error correction fallback for unknown words. |

---

**See also:** [[Initialization and Data Loading]] · [[German to Avelan Pipeline]] · [[Avelan to German Reverse Pipeline]] · [[Fuzzy Matching and Typo Tolerance]]
