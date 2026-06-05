# Getting Started and Usage

The Avelan Übersetzer is a single-page application (SPA) designed to facilitate translation between German and the constructed language (conlang) Avelan. This guide provides technical instructions for local setup and details the primary interaction flows within the user interface.

## Local Execution

The application is architected as a lightweight, dependency-free frontend system. It consists of a single HTML file `index.html` and a JSON linguistic database `vocab.json`.

### Running the Application

1. **Clone the Repository**: Ensure `index.html` and `vocab.json` are in the same directory.
2. **Web Server Requirement**: Due to security restrictions regarding the `fetch()` API for local files (CORS), the application must be served via a web server.
   - **Python**: Run `python -m http.server 8000` in the directory.
   - **Node.js**: Use `npx serve`.
   - **VS Code**: Use the "Live Server" extension.
3. **Access**: Navigate to `http://localhost:8000` (or the respective port).

### Boot Sequence

Upon loading, the application executes a lifecycle to prepare the translation engine:

1. `loadVocab()` is called to fetch the `vocab.json` file.
2. `buildIndexes(data)` processes the raw JSON into optimized runtime structures like `Set` and `Map` for O(1) lookups.
3. The UI "Translate" button is enabled once the loading bar reaches 100%.

For details on the initialization process, see **[[Initialization and Data Loading]]**.

---

## UI Components and Interaction

The interface is divided into a three-column grid layout designed for high-frequency translation tasks.

### Translation Workflow

The `translate()` function acts as the central orchestrator for the data flow.

| Feature | Component/Action | Technical Implementation |
| :--- | :--- | :--- |
| **Input** | Left Textarea (`#input-text`) | Triggers `onInputChange()` to update word counts |
| **Trigger** | Translate Button (`#translate-btn`) | Executes `translate()` |
| **Shortcut** | `Ctrl + Enter` | Captured by `handleKeydown()` |
| **Direction** | Swap Button (`.swap-btn`) | Toggles `isReverse` state and updates UI labels |
| **Output** | Right Textarea (`#output-text`) | Populated with processed tokens; set to `readonly` |

### Data Flow Diagram

```mermaid
graph TD
    User["User Input"] -- "Type/Paste" --> UI_Input["textarea#input-text"]
    UI_Input -- "oninput" --> JS_Count["onInputChange()"]

    User -- "Ctrl+Enter" --> JS_Key["handleKeydown()"]
    JS_Key -- "calls" --> JS_Trans["translate()"]

    User -- "Click" --> UI_Btn["button#translate-btn"]
    UI_Btn -- "onclick" --> JS_Trans

    subgraph "Translation Engine"
        JS_Trans --> Tense["detectTense()"]
        Tense --> Loop["Token Loop"]
        Loop --> Res["translateToken()"]
        Res --> Fuzzy["correctWord()"]
    end

    JS_Trans --> UI_Out["textarea#output-text"]
    UI_Out -- "Visual Feedback" --> Glow["applyGlowEffect()"]
```

---

## Advanced UI Features

### Tense Detection and Visual Feedback

The system performs real-time morphological analysis. When a user types, the `detectTense()` function scans the input against `vocab.rules.indicators`.

- **Neutral**: Default state.
- **Vergangenheit (Past)**: Triggered by words like "gestern" or "war". Applies `ba-` prefix.
- **Zukunft (Future)**: Triggered by words like "morgen" or "werde". Applies `fi-` prefix.

The UI updates the `.tense-badge` and applies a theme-colored glow to the panels (Red for past, Blue for future) via `updateTenseUI()`.

### Built-in Examples

The "Beispiele" section allows users to test the engine's capabilities immediately.

- **Implementation**: Clicking a chip calls `useExample(text)`, which populates the input and automatically triggers `translate()`.
- **Example Sentences**:
  - *Zukunft*: "Ich werde morgen in die Stadt gehen"
  - *Vergangenheit*: "Wir haben gestern das Buch lesen"
  - *Neutral*: "Der Hund ist groß und stark"

### Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + Enter` | Trigger translation |

### Output Management

- **Copy to Clipboard**: The `copyOutput()` function uses the `navigator.clipboard` API and triggers a `showToast()` notification for user feedback.
- **Clear All**: The `clearAll()` function resets both textareas, word counts, and resets the tense state to neutral.

### Logic-to-Entity Mapping

```mermaid
graph LR
    Input["'Hunde'"] --> Tokenizer["LETTER_RE (Regex)"]
    Tokenizer --> Resolution["translateToken()"]

    subgraph "Logic & Data Entities"
        Resolution -- "Check Plural" --> Plural["vocab.rules.plural_suffix"]
        Resolution -- "Check Verbs" --> VerbSet["verbSet (Set)"]
        Resolution -- "Lookup" --> Dict["dictionary (Object)"]
    end

    Plural --> Output["'hunden'"]
    VerbSet --> Output
    Dict --> Output
```

---

**See also:** [[Project Structure]] · [[Translation Engine]] · [[User Interface and Design]]
