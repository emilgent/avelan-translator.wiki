# Interactive UI Components

This page documents the JavaScript event handlers and UI state management functions within the Avelan Übersetzer application. These functions manage the lifecycle of a translation request, handle user input, maintain the application's state (such as translation direction), and provide visual feedback through the DOM.

## Overview of UI Interaction

The application operates as a Single Page Application (SPA) where user actions trigger immediate updates to the internal state and the DOM. The primary interactions include text input monitoring, keyboard shortcuts, direction toggling, and clipboard operations.

### UI Event Flow

```mermaid
graph TD
    User["User Interaction"] -- "Type in #input-text" --> onInputChange["onInputChange()"]
    User -- "Press Ctrl+Enter" --> handleKeydown["handleKeydown()"]
    User -- "Click #translate-btn" --> runTranslation["runTranslation()"]
    User -- "Click .swap-btn" --> swapDirection["swapDirection()"]

    onInputChange -- "Updates" --> wordCount["#word-count-display"]

    handleKeydown -- "Triggers" --> runTranslation

    runTranslation -- "Calls" --> translate["translateEngine"]
    runTranslation -- "Updates" --> tenseBadge["updateTenseBadge()"]
    runTranslation -- "Updates" --> panelGlow["Panel Glow Effects"]

    swapDirection -- "Toggles" --> isReverse["isReverse (Boolean)"]
    swapDirection -- "Updates" --> UI["Flags & Labels"]

    subgraph "State Management"
        isReverse
        currentTense["Global: currentTense"]
    end
```

---

## Core Event Handlers

### `onInputChange()`

Triggered by the `input` event on the source textarea. It calculates the current word count and updates the UI.

- **Implementation**: It splits the input string by whitespace and filters out empty strings to provide an accurate count.
- **DOM Update**: Updates the `innerText` of the `#word-count-display` element.

### `handleKeydown(event)`

A global listener on the input textarea to facilitate rapid translation.

- **Logic**: Checks if `event.ctrlKey` and `event.key === 'Enter'` are true.
- **Action**: If the condition is met, it prevents the default newline behavior and programmatically clicks the `#translate-btn`.

### `swapDirection()`

Toggles the translation direction between German→Avelan and Avelan→German.

- **State Change**: Flips the global boolean `isReverse`.
- **UI Updates**:
  - Swaps the language labels (`DEUTSCH` vs `AVELAN`) in the panel headers.
  - Swaps the flag emojis (🇩🇪 vs 💠).
  - Updates the placeholders in the textareas.
  - Clears the output field to prevent context mismatch.

---

## Translation Lifecycle and Post-Processing

When `runTranslation()` is invoked, it coordinates the engine and then applies visual updates based on the results.

### `runTranslation()` Logic

1. **Input Validation**: Checks if the input is empty; if so, it clears the output and exits.
2. **Engine Execution**: Calls `translateEngine(text, isReverse)`.
3. **Visual Feedback**:
   - Sets the output textarea value.
   - Calls `updateTenseBadge()` to reflect the detected tense.
   - Applies "glow" classes to the panels to indicate a successful run.

### Tense Badge and Panel Glow

The UI provides visual cues regarding the grammatical state of the translation.

| State | CSS Class | Badge Text | Border Effect |
| :--- | :--- | :--- | :--- |
| Neutral | `tense-neutral` | "PRÄSENS / NEUTRAL" | Standard Accent |
| Past | `tense-past` | "VERGANGENHEIT (ba-)" | Red Glow |
| Future | `tense-future` | "ZUKUNFT (fi-)" | Blue Glow |

**Implementation Details**:

- `updateTenseBadge()`: Reads the global `currentTense` variable and updates the `#tense-badge` element's class and text.
- The `panel-glow-past` and `panel-glow-future` classes are added/removed from the `.panel` elements based on the tense detected during the `translateEngine` run.

---

## Utility Functions

### `copyOutput()`

Copies the content of the translation output to the system clipboard.

- **Mechanism**: Uses `navigator.clipboard.writeText()`.
- **Feedback**: Triggers `showToast()` to confirm the action to the user.

### `clearAll()`

Resets the UI to its initial state.

- **Actions**: Clears both textareas, resets the word count to 0, and resets the tense badge to "Neutral".

### `useExample(text)`

Injects a predefined example sentence into the input field.

- **Workflow**: Updates `#input-text.value`, triggers `onInputChange()` to refresh the word count, and then immediately runs `runTranslation()`.

### `showToast(message)`

Displays a temporary notification message to the user.

- **Implementation**: Creates a `.toast` div, appends it to `document.body`, and removes it after 2.5 seconds via `setTimeout`.
- **Animation**: Uses a `toastUp` CSS keyframe for a slide-up entrance effect.

---

## UI Component Mapping

```mermaid
graph LR
    subgraph "JavaScript Functions"
        SD["swapDirection()"]
        OIC["onInputChange()"]
        UTB["updateTenseBadge()"]
        CO["copyOutput()"]
    end

    subgraph "DOM Elements"
        SB[".swap-btn"]
        IT["#input-text"]
        OT["#output-text"]
        TB["#tense-badge"]
        WCD["#word-count-display"]
    end

    subgraph "CSS States"
        NP[".tense-neutral"]
        PP[".tense-past / .panel-glow-past"]
        FP[".tense-future / .panel-glow-future"]
    end

    SD -- "Updates" --> SB
    OIC -- "Reads" --> IT
    OIC -- "Writes" --> WCD
    UTB -- "Applies" --> NP
    UTB -- "Applies" --> PP
    UTB -- "Applies" --> FP
    UTB -- "Target" --> TB
    CO -- "Reads" --> OT
```

---

**See also:** [[User Interface and Design]] · [[Layout and Theming]] · [[Getting Started and Usage]]
