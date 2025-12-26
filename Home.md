# Macro Manager - API Reference

The `Macro Manager` module exposes a global API that allows you to open custom macro windows, access tools, and manage macro lists programmatically.

## Global Access

You can access the API globally using the `MacroManager` class.

```javascript
// Open a custom window
MacroManager.Open(data);

// Open the tools dialog
MacroManager.Tools();
```

---

## Methods

### `MacroManager.Open(data)`

The main method to open a Macro Manager window. It automatically detects if the request is for a custom list of macros or a list from Compendiums based on the provided data.

**Syntax:**
```javascript
await MacroManager.Open(data);
```

**Parameters (`data` Object):**

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `title` | `String` | `"Macro Manager"` | The title displayed on the window header. |
| `macroList` | `String` | `""` | A string list of macro names separated by `;`. Use `##` prefix to create headers (e.g., `## Combat`). Ignored if `compendiumList` is provided. |
| `compendiumList` | `String` | `undefined` | *Optional.* A string list of Compendium keys separated by `;` (e.g., `dnd5e.spells`). If present, macros are loaded from these packs instead of the world. |
| `persistent` | `Boolean` | `true` | If `true`, the window remains open after clicking a macro. If `false`, it closes after execution. |
| `transparent` | `Boolean` | `false` | *Optional.* If `true`, renders the window without the standard Foundry background and borders, useful for HUD-like interfaces. |
| `settings` | `Object` | `{}` | *Optional.* Override visual settings for this specific window (see `settings` object below). |

**`settings` Object Properties:**

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `width` | `Number` | `400` | The width of the window in pixels. |
| `fontSize` | `Number` | `16` | Font size for buttons in pixels. |
| `headerColor` | `String` | `"#ffd43b"` | Text color for headers (Hex code). |
| `bgHeaderColor` | `String` | `"#ffffff"` | Background color for headers (often transparent in CSS, kept for legacy support). |
| `sort` | `Boolean` | `true` | If `true`, macros are sorted alphabetically automatically. |

**Examples:**

1. **Open a Custom List (Simple):**
   ```javascript
   MacroManager.Open({
       title: "Combat Actions",
       macroList: "Attack; Defend; ## Utility; Torch; Hide",
       persistent: true
   });
   ```

2. **Open from Compendiums (Advanced):**
   ```javascript
   MacroManager.Open({
       title: "Spells",
       compendiumList: "dnd5e.spells; dnd5e.class-features",
       settings: { 
           width: 500,
           headerColor: "#ff0000"
       },
       transparent: true
   });
   ```

---

### `MacroManager.Tools()`

Opens the utility tools for the module. Currently, this opens the "Get All Macro Names" dialog, which helps you extract macro names from compendiums to build your string lists.

**Syntax:**
```javascript
MacroManager.Tools();
```

---

### `MacroManager.getAllMacroLabelsFromCompendium()`

Directly opens the "Get All Macro Names" dialog. This is a helper function identical to calling `Tools()`.

**Syntax:**
```javascript
MacroManager.getAllMacroLabelsFromCompendium();
```
