# Fuzzy Matching and Typo Tolerance

The fuzzy matching subsystem in the Avelan Übersetzer provides a robust fallback mechanism when a direct dictionary lookup fails. It utilizes a Levenshtein-inspired edit-distance algorithm to identify the most likely intended word from the vocabulary, correcting common typographical errors such as deletions, transpositions, replacements, and insertions.

## Overview and Constraints

The system is designed to balance performance with accuracy by applying specific constraints on when and how fuzzy matching is executed.

- **Length Guard:** Fuzzy matching is only performed on tokens with a length between 4 and 18 characters inclusive. This prevents expensive computations on very short words (which often result in too many false positives) or excessively long strings.
- **Search Depth:** The engine generates candidates up to an edit distance of 2.
- **Target Scope:** Candidates are selected from the `lowerRank` index, which contains all known words from the `vocab.json` database.

---

## Candidate Generation (`editsOne`)

The core of the fuzzy matching logic is the `editsOne(word)` function. It generates a set of all possible strings that are exactly one edit away from the input word.

| Edit Type | Logic | Example (Input: "test") |
| :--- | :--- | :--- |
| **Deletion** | Removes one character at a time. | "est", "tst", "tet", "tes" |
| **Transposition** | Swaps two adjacent characters. | "etst", "tset", "tets" |
| **Replacement** | Replaces each character with every letter in the alphabet (a-z). | "aest", "best", "tast", etc. |
| **Insertion** | Inserts every letter in the alphabet at every possible position. | "atest", "taest", "teast", etc. |

### Recursive Expansion (Distance-2)

To find words within an edit distance of 2, the system performs a recursive expansion:

1. Generate all `editsOne` for the original word.
2. For every result in that set, generate another set of `editsOne`.
3. Collect all unique results.

---

## Selection and Ranking Heuristic

Once a set of candidates is generated, the system filters them against the known vocabulary (`lowerRank`). If multiple valid vocabulary words are found within the edit distance, a ranking heuristic is applied to select the "best" match.

### Ranking Logic

The selection process follows these priorities:

1. **Length Difference (`lenDiff`):** Candidates with a length closer to the original input word are prioritized.
2. **Frequency/Rank (`lowerRank`):** If length differences are equal, the word with the lower rank value (meaning it appeared earlier or more prominently in the `vocab.json` source) is selected.

---

## Data Flow: From Typo to Correction

### Typo Correction Pipeline

```mermaid
graph TD
    subgraph "Token Resolution"
        INPUT["Input Token (e.g., 'Hause')"] --> CLEAN["toLowerCase()"]
        CLEAN --> LOOKUP{"Direct Lookup?"}
    end

    subgraph "Fuzzy Subsystem"
        LOOKUP -- "No Match" --> GUARD{"Length 4-18?"}
        GUARD -- "Yes" --> E1["editsOne()"]
        E1 --> E2["Recursive editsOne()"]
        E2 --> FILTER["Filter against lowerRank"]
        FILTER --> RANK["Sort by lenDiff & Rank"]
    end

    subgraph "Result"
        RANK --> BEST["bestCandidate"]
        BEST --> RESULT["translateToken() returns Match"]
    end

    LOOKUP -- "Match Found" --> EXIT["Return Translation"]
    GUARD -- "No" --> EXIT
```

### Candidate Ranking Diagram

```mermaid
graph LR
    subgraph "Natural Language Space"
        TYPO["'Ghen' (Typo)"]
    end

    subgraph "Code Entity Space"
        TYPO --> FM["fuzzyMatch('ghen')"]
        FM --> EDITS["editsOne()"]
        EDITS --> CANDIDATES["['gehen', 'gen', 'ehen']"]
        CANDIDATES --> VOCAB_CHECK["lowerRank Index Check"]
        VOCAB_CHECK --> SORT["Sort Function"]

        SORT --> DIFF["Math.abs(cand.length - word.length)"]
        DIFF --> RANK_VAL["lowerRank[cand]"]
    end

    subgraph "Result"
        RANK_VAL --> WINNER["'gehen'"]
    end
```

---

## Worked Examples

| Input Token | Edit Distance | Candidate Set (Partial) | Winner | Reason |
| :--- | :--- | :--- | :--- | :--- |
| **"Frreund"** | 1 (Deletion) | `["Freund", "Frreun", ...]` | **Freund** | Exact match in `lowerRank` after one deletion. |
| **"Hause"** | 0 | N/A | **Hause** | Direct match in `lowerToKey`; fuzzy matching skipped. |
| **"Ghen"** | 1 (Insertion) | `["gehen", "ghenn", ...]` | **gehen** | `lenDiff` is 1, found in `lowerRank`. |
| **"Abnd"** | 1 (Insertion) | `["Abend", "band", ...]` | **Abend** | Found in `lowerRank`. |

---

**See also:** [[Translation Engine]] · [[German to Avelan Pipeline]] · [[Glossary]]
