# Dictionary, Verbs, and Nouns

This page documents the data categories within `vocab.json` that provide the core lexical mappings used by the translation engine. At runtime, these static JSON structures are transformed into optimized lookup indexes to facilitate high-speed translation and fuzzy matching.

## Top-Level Schema Overview

The `vocab.json` file is organized into several primary top-level keys. Each key serves a specific role in the `translateToken` pipeline.

| Key | Type | Purpose | Runtime Index |
| :--- | :--- | :--- | :--- |
| `ignore` | Array | Articles and particles to be filtered out. | `ignoreSet` |
| `names` | Array | Proper nouns that bypass translation. | `nameSet` |
| `verbs` | Array | German infinitives mapped to Avelan stems. | `verbSet` |
| `nouns` | Object | German nouns (singular) to Avelan counterparts. | `lowerToKey` |
| `dictionary` | Object | General-purpose word mappings. | `lowerToKey` |
| `rules` | Object | Morphological suffixes and tense indicators. | (Global constants) |

---

## Data Categories and Mapping Logic

### 1. The `dictionary` Category

The `dictionary` key handles pronouns, adjectives, adverbs, and all other parts of speech not covered by `verbs` or `nouns`. Examples include:

- `"ich"` → `"mi"`
- `"gut"` → `"vola"`
- `"und"` → `"val"`

**Implementation:** During `translateToken()`, if the token does not match any specialized set (`ignoreSet`, `nameSet`, `verbSet`, `nounSet`), it falls back to a general `lowerToKey` lookup, which covers the `dictionary` entries.

### 2. The `verbs` Category

Contains 500+ German verbs with their Avelan equivalents.

**Implementation:** Verbs are stored as a simple array or key-value mapping. The Avelan translation is derived by taking the German infinitive and applying the `ba-` (past) or `fi-` (future) prefix if a tense is detected.

**Runtime index:** `verbSet` — a `Set` object enabling O(1) membership checks.

**Avelan Logic:** In Avelan, the verb stem maps to the dictionary value; only the prefix changes based on the global `currentTense` variable.

### 3. The `nouns` Category

Contains German nouns mapped to their Avelan counterparts.

**Pluralization:** Nouns undergo a check for plural suffixes in German (e.g., "-en", "-e", "-n", "-s", "-er"). If a plural is detected, the engine looks up the singular stem and appends the Avelan plural suffix (`-en`).

**Runtime index:** `nounSet` — a `Set` for membership checks, plus entries in `lowerToKey` for lookups.

---

## Runtime Index Construction

When the application initializes via `loadVocab()`, it invokes `buildIndexes(data)` to convert the raw JSON into efficient `Set` and `Map` structures.

### Index Generation Process

```mermaid
graph TD
    subgraph "vocab.json Space"
        V_IGNORE["ignore (Array)"]
        V_NAMES["names (Array)"]
        V_VERBS["verbs (Array)"]
        V_NOUNS["nouns (Object)"]
        V_DICT["dictionary (Object)"]
    end

    subgraph "Code Entity Space (buildIndexes)"
        F_BI["buildIndexes(data)"]
        I_SET["ignoreSet (Set)"]
        N_SET["nameSet (Set)"]
        V_SET["verbSet (Set)"]
        L_MAP["lowerToKey (Map)"]
        R_MAP["reverseDict (Map)"]
    end

    V_IGNORE -->|forEach| I_SET
    V_NAMES -->|forEach| N_SET
    V_VERBS -->|forEach| V_SET
    V_NOUNS -->|Object.entries| L_MAP
    V_DICT -->|Object.entries| L_MAP

    L_MAP -->|Value-to-Key| R_MAP
    V_VERBS -->|Identity Mapping| R_MAP

    F_BI --- I_SET
    F_BI --- N_SET
    F_BI --- V_SET
    F_BI --- L_MAP
```

---

## Casing and Normalization Conventions

The translation engine relies on strict normalization to ensure matches are found regardless of user input casing:

1. **Lowercasing:** All keys in `lowerToKey` and elements in `verbSet`/`ignoreSet` are stored in lowercase.
2. **Lookup:** The `translateToken` function converts the input `token` to `lower` before performing any checks.
3. **Casing Restoration:** The `restoreCasing(original, translated)` function is called at the end of the resolution pipeline to ensure that if the input was "Haus", the output "voma" is capitalized as "Voma".

### Token Resolution Sequence

```mermaid
flowchart TD
    START(["translateToken(token)"]) --> NORM["Normalize to lowercase"]
    NORM --> IGNORE{"In ignoreSet?"}
    IGNORE -- "Yes" --> DISCARD["Return empty string"]
    IGNORE -- "No" --> NAME{"In nameSet?"}
    NAME -- "Yes" --> KEEP["Return original token"]
    NAME -- "No" --> VERB{"In verbSet?"}
    VERB -- "Yes" --> V_TRANS["Apply tense prefix + stem"]
    VERB -- "No" --> NOUN{"In nouns?"}
    NOUN -- "Yes" --> N_TRANS["Apply plural suffix if needed"]
    NOUN -- "No" --> DICT{"In dictionary?"}
    DICT -- "Yes" --> D_TRANS["Return mapped value"]
    DICT -- "No" --> FUZZY["Invoke fuzzyMatch()"]

    V_TRANS --> CASE["restoreCasing()"]
    N_TRANS --> CASE
    D_TRANS --> CASE
    FUZZY --> CASE
    CASE --> END(["Return Result"])
```

---

**See also:** [[Vocabulary Data]] · [[Rules Ignore List and Names]] · [[German to Avelan Pipeline]]
