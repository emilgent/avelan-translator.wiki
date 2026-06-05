# Avelan Übersetzer — Wiki

Welcome to the **Avelan Übersetzer** wiki! This is the comprehensive documentation for the Avelan translation engine — a client-side web application that translates between **German** and the constructed language **Avelan**.

## What is Avelan?

Avelan is a constructed language (conlang) designed with simplified morphology. It uses tense prefixes (`ba-` for past, `fi-` for future) and a plural suffix (`-en`) to express grammar, making it a streamlined system for experimentation and learning.

## System Overview

The Avelan Übersetzer is a lightweight, dependency-free **Single Page Application (SPA)** that runs entirely in the browser. It requires no backend server — all linguistic logic is processed client-side using JavaScript.

### Functional Components

| Feature | Description |
| :--- | :--- |
| **Directional Translation** | Supports both German → Avelan and Avelan → German translation |
| **Tense Detection** | Automatically identifies past, future, or neutral tenses based on trigger words |
| **Morphology** | Applies prefixes (`ba-`, `fi-`) for tenses and suffixes (`-en`) for plurals |
| **Fuzzy Matching** | Uses edit-distance algorithms to suggest corrections for unknown/misspelled German words |
| **Dark Theme UI** | Modern dark interface with color-coded tense indicators |

### Architecture: Three-File Design

The project follows a minimal three-file architecture:

| File | Role |
| :--- | :--- |
| `index.html` | Monolithic SPA containing HTML structure, CSS styling, and the JavaScript translation engine |
| `vocab.json` | Structured JSON linguistic database with vocabulary, grammar rules, and tense indicators |
| `README.md` | High-level documentation, feature list, and usage instructions |

### Translation Pipeline

```mermaid
graph TD
    subgraph "Natural Language Space (Input)"
        IN["'Ich werde morgen lesen'"]
    end

    subgraph "Code Entity Space (Logic)"
        INIT["DOMContentLoaded"] --> LV["loadVocab()"]
        LV --> BI["buildIndexes()"]

        IN --> TR["translate()"]
        TR --> DT["detectTense()"]
        DT --> TOK["LETTER_RE.split()"]
        TOK --> TT["translateToken()"]

        subgraph "Linguistic Resolution"
            TT --> IG["ignoreSet.has()"]
            TT --> VS["verbSet.has()"]
            TT --> NS["nounSet.has()"]
            TT --> FM["getFuzzyMatch()"]
        end
    end

    subgraph "Natural Language Space (Output)"
        TT --> OUT["'fi-lesen'"]
    end

    style IN stroke-dasharray: 5 5
    style OUT stroke-dasharray: 5 5
```

### Runtime Data Flow

```mermaid
graph LR
    subgraph "Storage (Files)"
        VJ["vocab.json"]
        IH["index.html"]
    end

    subgraph "Runtime Memory (JavaScript)"
        VJ -- "fetch" --> LV["loadVocab()"]
        LV -- "parse" --> GDB["global vocab object"]

        GDB --> BI["buildIndexes()"]
        BI --> RS["reverseDict"]
        BI --> RL["reverseLemmaDict"]
        BI --> LK["lowerToKey"]
    end

    subgraph "UI Layer"
        IH -- "render" --> UI["Translator Grid"]
        UI -- "events" --> TR["translate()"]
    end
```

## Quick Start

1. Ensure `index.html` and `vocab.json` are in the same directory.
2. Open `index.html` in any modern web browser (via a local server due to `fetch()` CORS restrictions).
3. The `loadVocab()` function automatically fetches the linguistic data and enables the translate button.

For detailed setup instructions, see **[[Getting Started and Usage]]**.

## Wiki Contents

- **[[Getting Started and Usage]]** — How to run the app, keyboard shortcuts, example chips
- **[[Project Structure]]** — Three-file architecture, CSS variables, runtime dependency graph
- **[[Translation Engine]]** — Overview of the translation engine subsystem
- **[[Initialization and Data Loading]]** — `loadVocab()`, `buildIndexes()`, in-memory indexes
- **[[German to Avelan Pipeline]]** — Tokenization, tense detection, morphology steps
- **[[Avelan to German Reverse Pipeline]]** — `swapDirection()`, reverse dictionary lookup
- **[[Fuzzy Matching and Typo Tolerance]]** — `editsOne()`, edit distance 2, ranking
- **[[Vocabulary Data]]** — Overview of `vocab.json` structure
- **[[Dictionary Verbs and Nouns]]** — Dictionary entries, verbSet, nounSet
- **[[Rules Ignore List and Names]]** — `past_prefix`, `future_prefix`, `plural_suffix`, ignoreSet
- **[[User Interface and Design]]** — UI overview
- **[[Layout and Theming]]** — CSS variables, dark theme, color coding
- **[[Interactive UI Components]]** — `updateUI()`, `showToast()`, shimmer state, example chips
- **[[Glossary]]** — Key terms (Avelan, conlang, tense prefix, fuzzy matching, etc.)
