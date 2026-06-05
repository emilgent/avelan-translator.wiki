# Initialization and Data Loading

This page details the boot sequence of the Avelan Translator. When the application starts, it transitions from a static HTML state to a functional translation engine by fetching linguistic data, building high-performance lookup indexes, and populating the user interface components.

## The Boot Sequence

The initialization process is triggered by the `DOMContentLoaded` event listener. This ensures that the DOM tree is fully parsed before the script attempts to interact with UI elements or start the data fetch.

### Lifecycle Overview

1. **Event Trigger**: `window.addEventListener('DOMContentLoaded', ...)` starts the sequence.
2. **UI Locking**: The translation button is disabled, and the loading bar is displayed.
3. **Data Fetch**: `loadVocab()` initiates an asynchronous fetch for `vocab.json`.
4. **Indexing**: `buildIndexes()` transforms the raw JSON object into specialized sets and maps for O(1) lookup performance.
5. **UI Population**: `buildLegend()` generates the visual word list at the bottom of the page.
6. **Ready State**: The loading bar is hidden, and the translation button is enabled.

### System Initialization Flow

```mermaid
graph TD
    subgraph "Natural Language Space (User View)"
        A["User opens index.html"] --> B["'Laden...' progress bar visible"]
        H["Ready to translate"]
    end

    subgraph "Code Entity Space (JavaScript Engine)"
        B --> C["DOMContentLoaded listener"]
        C --> D["loadVocab() function"]
        D -- "fetch('vocab.json')" --> E["vocab variable (global)"]
        E --> F["buildIndexes()"]
        F --> G["buildLegend()"]
        G --> H
    end

    style B stroke-dasharray: 5 5
    style H stroke-dasharray: 5 5
```

---

## Vocabulary Loading (`loadVocab`)

The `loadVocab()` function is an asynchronous wrapper around the Fetch API. It populates the global `vocab` variable which serves as the "Source of Truth" for the entire application.

| Step | Action |
| :--- | :--- |
| 1 | Fetch `vocab.json` |
| 2 | Parse JSON response |
| 3 | Assign to global `vocab` |
| 4 | Error handling: logs to console if fetch fails |

---

## Runtime Index Construction (`buildIndexes`)

To ensure translation happens instantaneously, the engine does not iterate over the raw `vocab` object during translation. Instead, `buildIndexes()` constructs several specialized data structures.

### Primary Lookup Structures

- **`verbSet` / `nameSet` / `ignoreSet`**: `Set` objects created from `vocab.verbs`, `vocab.names`, and `vocab.ignore` for high-speed membership checks.
- **`lowerToKey`**: A map of lowercase German words to their original casing in the dictionary. This allows the engine to find "Haus" even if the user types "haus".
- **`lowerRank`**: A dictionary where keys are lowercase German words and values are their index (rank) in the original list. This is used by the [[Fuzzy Matching and Typo Tolerance|Fuzzy Matching]] algorithm to prioritize more common words.

### Reverse Translation Structures

For Avelan → German translation, the engine builds reverse maps:

- **`reverseDict`**: Maps Avelan values back to German keys (e.g., `"val" → "und"`).
- **`reverseLemmaDict`**: Specifically for verbs and nouns, mapping the Avelan base form back to the German lemma.

### Data Transformation Mapping

```mermaid
graph LR
    subgraph "vocab.json (JSON Data)"
        VJ_V["verbs"]
        VJ_N["nouns"]
        VJ_D["dictionary"]
        VJ_I["ignore"]
    end

    subgraph "Runtime Memory (JS Entities)"
        RS_VS["verbSet (Set)"]
        RS_NS["nameSet (Set)"]
        RS_IS["ignoreSet (Set)"]
        RS_LTK["lowerToKey (Map)"]
        RS_RD["reverseDict (Map)"]
    end

    VJ_V --> RS_VS
    VJ_I --> RS_IS
    VJ_D --> RS_LTK
    VJ_D --> RS_RD
    VJ_N --> RS_RD
```

---

## UI Legend Generation (`buildLegend`)

The `buildLegend()` function populates the `#vocab-legend` element. It iterates through the `vocab.dictionary` and `vocab.nouns` to create visual "chips" that help the user learn the language.

1. **Sorting**: It collects keys from both categories and sorts them alphabetically.
2. **Element Creation**: For each entry, it creates a `div` with the class `.legend-item`.
3. **HTML Injection**: It formats the content as `German: Avelan` and appends it to the DOM.

---

## UI State Lifecycle

The initialization process manages the interactive state of the UI to prevent user errors during data loading.

| UI Element | Initial State (HTML) | Loading State | Ready State |
| :--- | :--- | :--- | :--- |
| **Translate Button** | Enabled | `disabled = true` | `disabled = false` |
| **Loading Bar** | `display: none` | `display: block` | `display: none` |
| **Input Area** | Editable | Editable | Editable |

---

**See also:** [[Translation Engine]] · [[Vocabulary Data]] · [[Project Structure]]
