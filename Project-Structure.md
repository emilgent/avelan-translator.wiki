# Project Structure

This page describes the architectural layout of the Avelan Übersetzer codebase. The project follows a lightweight, three-file architecture designed for portability and zero-dependency execution in modern web browsers.

## Three-File Architecture

The application is composed of three primary files that separate concerns between the user interface/logic, the linguistic data, and documentation.

| File | Role | Technical Description |
| :--- | :--- | :--- |
| `index.html` | **Monolithic SPA** | Contains the HTML5 structure, CSS3 styling (using CSS variables), and the core JavaScript translation engine. |
| `vocab.json` | **Linguistic Database** | A structured JSON object containing vocabulary, grammar rules, and tense indicators used for morphological analysis. |
| `README.md` | **Documentation** | High-level overview, feature list, and usage instructions for the end-user. |

### Architectural Decision: Monolithic SPA

The decision to bundle the CSS and JavaScript directly within `index.html` ensures that the translator remains a "single-file" application from a deployment perspective (excluding the external data fetch of `vocab.json`). This eliminates the need for build tools, transpilers, or complex asset pipelines.

---

## Runtime Dependency and Data Flow

At runtime, the application operates as a data-driven system where the logic in `index.html` is strictly separated from the linguistic definitions in `vocab.json`.

### Initialization Sequence

1. **DOM Loading**: The browser loads `index.html` and parses the internal `<style>` and `<script>` blocks.
2. **Data Fetching**: The `loadVocab()` function is triggered by the `DOMContentLoaded` event, fetching `vocab.json` via the Fetch API.
3. **Indexing**: Once fetched, `buildIndexes()` processes the raw JSON into optimized runtime structures like `Set` for O(1) lookups and `Map` for reverse dictionaries.
4. **UI Ready**: The "Übersetzen" button is enabled, and the loading bar is hidden.

For full details on initialization, see **[[Initialization and Data Loading]]**.

### Translation Engine Data Flow

```mermaid
graph TD
    Input["'Ich werde morgen gehen' (User Input)"] -- "LETTER_RE (Regex)" --> Tokens["Token Array"]

    subgraph "index.html :: Translation Engine"
        Tokens -- "detectTense()" --> TenseState["Global currentTense"]
        TenseState -- "vocab.rules.indicators" --> Logic["Morphological Logic"]

        Tokens -- "translateToken()" --> Resolution{Resolution Path}

        Resolution -- "ignoreSet" --> Skip["Filtered (Articles)"]
        Resolution -- "verbSet" --> Verb["ba-/fi- Prefixing"]
        Resolution -- "nameSet" --> Pass["Pass-through"]
        Resolution -- "lowerToKey" --> Dict["Dictionary Lookup"]
    end

    subgraph "vocab.json :: Data Space"
        Rules["vocab.rules"]
        Verbs["vocab.verbs"]
        Nouns["vocab.nouns"]
    end

    Logic -.-> Rules
    Verb -.-> Verbs
    Dict -.-> Nouns

    Resolution -- "editsOne() / editsTwo()" --> Fuzzy["Fuzzy Matcher"]

    Skip --> Output["'Ich fi-gehen morgen' (Avelan)"]
    Verb --> Output
    Pass --> Output
    Dict --> Output
    Fuzzy --> Output
```

---

## System Component Mapping

The relationship between the UI components in the HTML and the underlying JavaScript logic is tightly coupled via event listeners.

### UI to Code Mapping

```mermaid
graph LR
    subgraph "Browser DOM (index.html)"
        UI_Input["textarea#input-text"]
        UI_Output["textarea#output-text"]
        UI_Btn["button#translate-btn"]
        UI_Tense["div#tense-badge"]
    end

    subgraph "JavaScript Logic (index.html)"
        FN_Translate["translate()"]
        FN_Input["onInputChange()"]
        FN_UI["updateTenseBadge()"]
        VAR_Dir["isGermanToAvelan"]
    end

    UI_Input -- "oninput" --> FN_Input
    UI_Btn -- "onclick" --> FN_Translate
    FN_Translate -- "updates" --> UI_Output
    FN_Translate -- "calls" --> FN_UI
    FN_UI -- "modifies classList" --> UI_Tense
    VAR_Dir -- "toggled by" --> FN_Swap["swapDirection()"]
```

### Key Logic Structures

The translation engine relies on several high-performance structures initialized during the boot phase:

- **`ignoreSet`**: Created from `vocab.ignore`, used to filter out German articles.
- **`verbSet`**: Created from `vocab.verbs`, used to identify tokens that require tense-prefixing (`ba-` or `fi-`).
- **`nounSet`**: Created from `vocab.nouns`, used to identify tokens that may need plural suffixes.
- **`lowerToKey`**: A normalized mapping of all dictionary keys to their original casing, facilitating case-insensitive lookups while preserving output formatting.

---

**See also:** [[Translation Engine]] · [[Vocabulary Data]] · [[Layout and Theming]]
