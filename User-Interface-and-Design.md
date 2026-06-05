# User Interface and Design

The Avelan Übersetzer is built as a high-performance Single Page Application (SPA). Its interface is designed to facilitate rapid translation between German and Avelan through a focused, three-column layout. The UI layer is responsible for real-time state management, such as word counting and tense visualization, while providing a responsive experience across desktop and mobile devices.

## Layout Overview

The interface is structured around a central `main` container that houses the `.translator-grid`. This grid defines the core interactive area of the application.

### The Three-Column Grid

The primary workspace is divided into three distinct functional areas:

1. **Input Panel (Left):** A dedicated area for users to enter German or Avelan text. It features a character/word counter in the footer.
2. **Controls Column (Center):** Contains the direction-swap mechanism, the primary translation trigger, and the dynamic tense indicator.
3. **Output Panel (Right):** Displays the translated result in a read-only format with quick-action buttons for copying text to the clipboard.

### Supplementary Sections

Below the main translator grid, the UI provides context and discovery tools:

- **Examples Section:** A collection of "chips" that allow users to inject pre-defined sentences into the translator to test specific grammar rules.
- **Legend Section:** A dynamically generated list of common words, populated during the boot sequence.

### UI Component Mapping

```mermaid
graph TD
    subgraph "Input Space"
        A["#input-text (Textarea)"]
        B["#input-count (Footer)"]
    end

    subgraph "Control Space"
        C["#translate-btn (Button)"]
        D["#swap-btn (Button)"]
        E["#tense-badge (Indicator)"]
    end

    subgraph "Output Space"
        F["#output-text (Textarea)"]
        G["#copy-btn (Button)"]
    end

    A -- "onInputChange()" --> B
    D -- "swapDirection()" --> A
    C -- "translate()" --> F
    F -- "updateTenseUI()" --> E
    G -- "copyOutput()" --> H["Clipboard/Toast"]

    style A stroke-dasharray: 5 5
    style F stroke-dasharray: 5 5
```

---

## Visual Design and Theming

The application utilizes a sophisticated CSS variable system defined in `:root`. This system manages a "Dark Mode" aesthetic with specific semantic colors for linguistic states (e.g., `--past-color` and `--future-color`).

The UI uses visual feedback to signal system states:

- **Glow Effects:** The `.panel:focus-within` state uses `--accent-glow` to highlight the active workspace.
- **Tense State:** The UI shifts its color profile based on the detected tense of the input, updating the `.tense-badge` and the output panel's border.
- **Animations:** A shimmer effect is used on the `#loading-bar` during the initial `vocab.json` fetch.

For a deep dive into the CSS architecture and responsive breakpoints, see **[[Layout and Theming]]**.

---

## Interactive Behavior and State

The UI is highly reactive, driven by a suite of event listeners attached during the `DOMContentLoaded` event.

### Key Interactions

- **Real-time Feedback:** As the user types, `onInputChange()` updates the UI counters.
- **Keyboard Shortcuts:** The interface supports `Ctrl+Enter` via `handleKeydown()` to trigger translations without leaving the keyboard.
- **Directional Toggling:** The `swapDirection()` function handles the complex task of swapping labels, flags, and clearing the state to prevent cross-language pollution.

### Translation UI Lifecycle

```mermaid
sequenceDiagram
    participant U as User
    participant JS as Event Handlers
    participant TE as Translation Engine
    participant DOM as UI Elements

    U->>DOM: Types in #input-text
    JS->>DOM: update #input-count
    U->>JS: Clicks #translate-btn
    JS->>DOM: Add .loading class
    JS->>TE: execute translate()
    TE-->>JS: return result + tense
    JS->>DOM: update #output-text
    JS->>DOM: updateTenseUI(tense)
    JS->>DOM: showToast("Übersetzung abgeschlossen")
```

For detailed documentation on specific JavaScript handlers and state transitions, see **[[Interactive UI Components]]**.

---

**See also:** [[Layout and Theming]] · [[Interactive UI Components]] · [[Getting Started and Usage]]
