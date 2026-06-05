# Layout and Theming

The visual design of the Avelan Übersetzer is built as a dark-themed, single-page application (SPA) that emphasizes structural clarity and linguistic state feedback. The system utilizes a modern CSS architecture based on CSS Custom Properties (variables) to manage themes and semantic states (like grammatical tenses).

## CSS Architecture and Theme System

The application uses a `:root` variable system to define its color palette and UI constants. This ensures consistency across components and allows for easy global adjustments.

### Global Variables

The following variables define the core visual identity:

- **Surface Colors**: `--bg` (#121212), `--surface` (#1e1e1e), and `--surface-alt` (#252525) create a layered depth effect.
- **Accent System**: `--accent` (#00adb5) is used for primary actions, borders, and branding.
- **Tense Colors**: Specific semantic colors are reserved for grammatical states:
  - `--past-color`: #ff6b6b (red)
  - `--future-color`: #5ba4f5 (blue)

### Layout Structure

The primary interface is organized using a three-column CSS Grid (`.translator-grid`).

| Column | Class/ID | Purpose |
| :--- | :--- | :--- |
| **Left** | `.panel` | Input area for source text |
| **Center** | `.controls` | Direction swap, translation trigger, and tense indicators |
| **Right** | `.panel` | Read-only output area for translated text |

---

## Component Implementation

### Panel System

The `.panel` is the fundamental container for the translator. It consists of three distinct vertical segments:

1. **`.panel-header`**: Contains the `.lang-tag` (flag and label) and utility buttons like "Clear" or "Copy".
2. **`textarea`**: The main interaction point. The output textarea is marked `readonly` and styled with an italic font and accent color to distinguish it from input.
3. **`.panel-footer`**: Displays metadata, such as the character/word count via the `onInputChange()` handler.

### Tense Badges and Semantic States

The application visually communicates the detected grammatical tense of the input sentence through the `.tense-badge` component. The JavaScript function `updateUI()` dynamically applies classes to this badge and the output panel based on the global `currentTense` variable.

| Tense State | CSS Class | Visual Feedback |
| :--- | :--- | :--- |
| **Neutral** | `.tense-neutral` | Muted gray border/text |
| **Vergangenheit** | `.tense-past` | Reddish glow and border (`--past-color`) |
| **Zukunft** | `.tense-future` | Bluish glow and border (`--future-color`) |

---

## Visual Effects and Animations

### Loading-Bar Shimmer

During the initial vocabulary fetch in `loadVocab()`, a loading bar is displayed. It features a "shimmer" animation created by a moving linear gradient background.

- **Implementation**: The `.loading-fill` uses an `@keyframes shimmer` that translates a background gradient from `-200%` to `200%` over 2 seconds.

### Pulse and Glow

- **Header Pulse**: The `.pulse-dot` next to the title uses a `pulse` animation that modulates `opacity` and `box-shadow` to create a "heartbeat" effect.
- **Focus Glow**: Panels use `box-shadow: 0 0 24px var(--accent-glow)` when a child element (like the textarea) is focused.

### Toast Notifications

When text is copied to the clipboard via `copyOutput()`, a `.toast` element is appended to the body. It uses a slide-up animation (`toastUp`) and is automatically removed after 2.5 seconds using `setTimeout`.

---

## Color Coding Reference

| Element | Condition | Color |
| :--- | :--- | :--- |
| Tense Badge | Vergangenheit (Past) | 🔴 Red (#ff6b6b) |
| Tense Badge | Zukunft (Future) | 🔵 Blue (#5ba4f5) |
| Tense Badge | Neutral | ⚪ Gray |
| Accent / Borders | Default | Teal (#00adb5) |
| Background | Main | Dark (#121212) |
| Surface | Panels | #1e1e1e |

---

## Responsive Design

The layout transitions from a side-by-side grid to a vertical stack at a breakpoint of **780px**.

### Media Query Adjustments

- **Grid Transformation**: The `.translator-grid` switches from `grid-template-columns: 1fr 110px 1fr` to `display: flex; flex-direction: column;`.
- **Control Reorientation**: The `.controls` column changes its `padding-top` and the `.swap-btn` is hidden to simplify the mobile view.
- **Header Scaling**: Font sizes for `h1` and `textarea` are reduced to accommodate smaller screens.

### Tense State Transition Logic

```mermaid
graph TD
    subgraph "Natural Language Space"
        Input["'Ich werde gehen'"]
    end

    subgraph "Code Entity Space (index.html)"
        Detect["detectTense()"]
        TenseVar["currentTense"]
        UIUpdate["updateUI()"]

        subgraph "CSS State Classes"
            Neut[".tense-neutral"]
            Past[".tense-past"]
            Fut[".tense-future"]
        end
    end

    Input --> Detect
    Detect -->|"Sets 'Zukunft'"| TenseVar
    TenseVar --> UIUpdate
    UIUpdate -->|"Applies"| Fut
    UIUpdate -->|"Removes"| Neut
    UIUpdate -->|"Removes"| Past
```

---

**See also:** [[User Interface and Design]] · [[Interactive UI Components]] · [[Project Structure]]
