# Avelan to German Reverse Pipeline

This page documents the reverse translation pipeline — from Avelan input back to German. The reverse path is significantly simpler than the forward path, as Avelan is designed as a 1-to-1 mapping language without the complex article requirements of German.

## Activating Reverse Mode: `swapDirection()`

The reverse translation is activated by clicking the swap button (`.swap-btn`) in the UI, which calls the `swapDirection()` function.

### State Change

- Flips the global boolean `isReverse`.
- Swaps the language labels (`DEUTSCH` ↔ `AVELAN`) in the panel headers.
- Swaps the flag emojis (🇩🇪 ↔ 💠).
- Updates the placeholders in the textareas.
- Clears the output field to prevent context mismatch.

When `isReverse` is `true`, the `translate()` function routes each token through `translateTokenReverse()` instead of `translateToken()`.

---

## Reverse Resolution (`translateTokenReverse`)

The reverse resolution uses specialized indexes built during initialization by `buildIndexes()` (see [[Initialization and Data Loading]]).

### Implementation Logic

1. **Direct Mapping**: It first checks `reverseDict`, which maps Avelan words directly back to their primary German lemma.
2. **Lemma Fallback**: If not found (often due to prefixes/suffixes), it checks `reverseLemmaDict`. This index is populated during `buildIndexes()` to ensure that even if a word was indexed under a specific category, it can be retrieved by its Avelan string.
3. **Fuzzy Fallback**: Similar to the forward path, it utilizes `findBestMatch()` if no direct reverse mapping exists (see [[Fuzzy Matching and Typo Tolerance]]).

### Avelan Reverse Lookup Flow

```mermaid
graph LR
    AvelanInput["'balun' (Avelan)"] -- "1. Lookup" --> RD["reverseDict"]
    AvelanInput -- "2. Fallback" --> RLD["reverseLemmaDict"]

    subgraph "Code Entity Space (buildIndexes)"
        RD["reverseDict (Map)"]
        RLD["reverseLemmaDict (Map)"]
    end

    RD -- "Found" --> GermanOutput["'gehen' (German)"]
    RLD -- "Found" --> GermanOutput

    GermanOutput --> UI["update UI Output Panel"]
```

---

## How Reverse Indexes Are Built

During `buildIndexes()`, the engine constructs two critical reverse-lookup structures:

### `reverseDict`

Maps Avelan translation values back to their German source keys. Built by iterating through `vocab.dictionary`, `vocab.verbs`, and `vocab.nouns` and swapping key↔value.

Example entries:
| Avelan Key | German Value |
| :--- | :--- |
| `val` | `und` |
| `voma` | `Haus` |
| `hav` | `haben` |

### `reverseLemmaDict`

Stores the base (lemma) forms of Avelan words specifically for verbs and nouns. This allows the engine to resolve words even when they have been morphologically modified (e.g., prefixed with `ba-` or `fi-`).

---

## Key Functions and Data Structures

| Entity | Role |
| :--- | :--- |
| `translateTokenReverse()` | Main logic for Avelan → German resolution. |
| `swapDirection()` | Toggles the `isReverse` state and updates UI flags/labels. |
| `reverseDict` | Map of Avelan strings back to German strings. |
| `reverseLemmaDict` | Map of Avelan base forms back to German lemmas. |
| `isReverse` | Global boolean controlling translation direction. |

---

## Comparison: Forward vs. Reverse Pipeline

| Aspect | German → Avelan | Avelan → German |
| :--- | :--- | :--- |
| **Primary function** | `translateToken()` | `translateTokenReverse()` |
| **Article handling** | Filters via `ignoreSet` | Not applicable |
| **Tense prefixing** | Adds `ba-`/`fi-` prefixes | Strips prefixes during lookup |
| **Plural handling** | Appends `-en` suffix | N/A |
| **Lookup structures** | `verbSet`, `nounSet`, `lowerToKey` | `reverseDict`, `reverseLemmaDict` |
| **Fuzzy matching** | Yes | Yes |

---

**See also:** [[German to Avelan Pipeline]] · [[Translation Engine]] · [[Initialization and Data Loading]]
