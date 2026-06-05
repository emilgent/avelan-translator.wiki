# Glossary

This page provides technical definitions for the linguistic concepts, codebase-specific identifiers, and data structures used in the Avelan Translator. It serves as a reference for engineers to understand the mapping between the Avelan language logic and the JavaScript implementation.

---

## 1. Core Translation Concepts

The following terms define the linguistic rules of Avelan as implemented in the engine.

| Term | Definition | Implementation Detail |
| :--- | :--- | :--- |
| **Avelan** | A constructed language (conlang) designed as the target language for this translator. | The entire application is built to translate German ↔ Avelan. |
| **Conlang** | Short for "constructed language" — a language that has been artificially created rather than having evolved naturally. | Avelan is the conlang used by this project. |
| **Tense (Tempus)** | The temporal state of a translation: Neutral, Past, or Future. | Controlled by the global `currentTense` variable. |
| **Indicator** | German words that trigger a change in the translation's tense. | Defined in `vocab.rules.indicators` and processed in `detectTense()`. |
| **Tense Prefix** | A 2–3 letter string prepended to verbs based on the detected tense. | `ba-` (Past) and `fi-` (Future). |
| **Plural Suffix** | A string appended to nouns when a plural form is detected in German. | `-en` suffix applied in `translateToken()`. |
| **Ignore List** | A collection of German functional words (mostly articles) removed during translation. | Stored in `ignoreSet` and sourced from `vocab.ignore`. |
| **Fuzzy Matching** | An error-correction mechanism that finds the closest known word when a direct lookup fails. Uses Levenshtein-style edit distance. | Implemented via `editsOne()` and `fuzzyMatch()`. |
| **Edit Distance** | The minimum number of single-character edits (insertions, deletions, substitutions, transpositions) required to change one word into another. | The engine supports up to edit distance 2. |
| **Morphology** | The study and application of word-form transformations (prefixes, suffixes). | Avelan uses `ba-`/`fi-` prefixes for tense and `-en` suffix for plural. |
| **Tokenization** | The process of splitting input text into discrete units (tokens) for individual processing. | Uses `LETTER_RE` regex: `/[A-Za-zÄÖÜäöüß]+/g`. |
| **BPE** | Byte Pair Encoding — a structure referenced in the vocabulary mapping. | Used in the vocabulary data organization. |

---

## 2. Code Entity Space: Data Structures

These identifiers represent the runtime indexes built from `vocab.json` to ensure O(1) lookup performance.

| Identifier | Type | Purpose |
| :--- | :--- | :--- |
| **`LETTER_RE`** | `RegExp` | Splits text into alphabetic words and non-alphabetic separators. |
| **`verbSet`** | `Set` | Contains all known German verbs for O(1) membership checks. |
| **`nounSet`** | `Set` | Contains all known German nouns for membership checks. |
| **`nameSet`** | `Set` | Contains proper nouns that bypass translation. |
| **`ignoreSet`** | `Set` | Contains articles and particles to be filtered from output. |
| **`lowerToKey`** | `Map` | Maps lowercase German words to their original casing as found in `vocab.json`. Enables case-insensitive lookup. |
| **`reverseDict`** | `Map` | Maps exact Avelan strings back to German for reverse translation. |
| **`reverseLemmaDict`** | `Map` | Maps Avelan base forms back to German lemmas for reversing prefixed/suffixed words. |
| **`lowerRank`** | `Object` | Stores the "importance" or "frequency" of a word based on its index in `vocab.json`. Used as a tie-breaker in fuzzy matching. |
| **`currentTense`** | `String` | Global state variable (`'neutral'`, `'past'`, `'future'`) that influences verb prefixing. |
| **`isReverse`** | `Boolean` | Global flag controlling whether translation runs German→Avelan or Avelan→German. |
| **`skipNextWhitespace`** | `Boolean` | Flag used during the `translateToken` loop to prevent double-spacing after article removal. |

---

## 3. Key Functions

| Function | Purpose |
| :--- | :--- |
| **`loadVocab()`** | Fetches `vocab.json` and populates the global `vocab` object. |
| **`buildIndexes()`** | Transforms raw JSON into optimized `Set` and `Map` structures. |
| **`buildLegend()`** | Generates the visual word list ("chips") at the bottom of the page. |
| **`translate()`** | Main orchestrator: tokenizes input, detects tense, iterates tokens, joins output. |
| **`detectTense()`** | Scans tokens for indicator words and sets `currentTense`. |
| **`translateToken()`** | Resolves a single German token to its Avelan equivalent. |
| **`translateTokenReverse()`** | Resolves a single Avelan token back to German. |
| **`editsOne()`** | Generates all possible strings with edit distance 1 (deletes, transpositions, replaces, inserts). |
| **`fuzzyMatch()`** / **`getBestMatch()`** | Orchestrates fuzzy matching, checking distance 1 then distance 2. |
| **`swapDirection()`** | Toggles `isReverse` and updates UI flags/labels. |
| **`updateTenseBadge()`** | Updates CSS classes of the tense indicator based on `currentTense`. |
| **`onInputChange()`** | Updates word count display on input. |
| **`handleKeydown()`** | Captures `Ctrl+Enter` to trigger translation. |
| **`copyOutput()`** | Copies output text to clipboard. |
| **`clearAll()`** | Resets all UI state to defaults. |
| **`useExample(text)`** | Injects a predefined example and runs translation. |
| **`showToast(message)`** | Displays a temporary notification. |
| **`restoreCasing()`** | Restores original capitalization to translated output. |

---

## 4. Translation Pipeline Diagram

```mermaid
graph TD
    Input["German String"] -->|split| LETTER_RE["LETTER_RE (Regex)"]
    LETTER_RE -->|Tokens| DT["detectTense()"]
    DT -->|Sets| CT["currentTense (Global State)"]

    subgraph "Token Resolution Loop"
        T["translateToken()"]
        IS["ignoreSet (O(1) Check)"]
        NS["nameSet (Pass-through)"]
        VS["verbSet (Prefix Logic)"]
        DICT["dictionary (Lookup)"]
        FM["getBestMatch() (Fuzzy Fallback)"]
    end

    CT --> T
    T --> IS
    T --> NS
    T --> VS
    T --> DICT
    DICT -->|Not Found| FM

    T -->|Join| Output["Avelan String"]
```

---

**See also:** [[Translation Engine]] · [[Vocabulary Data]] · [[Fuzzy Matching and Typo Tolerance]]
