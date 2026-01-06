# Macro Manager - API Reference

The `Macro Manager` module exposes a global API.

## Global Access

You can access the API globally using the `MacroManager` class.

```javascript
// Open the Visual Builder
MacroManager.BuildMacro();

// Open a custom window directly
MacroManager.Open(data);
```

---

## Methods

### `MacroManager.BuildMacro()`

Opens the **Visual Builder** interface. This is the easiest way to create a Macro Manager. It allows you to select macros from your World or Compendiums and automatically generates a macro script for you.

**Syntax:**
```javascript
MacroManager.BuildMacro();
```

---

### `MacroManager.Open(data)`

Opens a custom Macro Manager window with a specific list of macros.

**Syntax:**
```javascript
await MacroManager.Open(data);
```

**Parameters (`data` Object):**

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `title` | `String` | `"Macro Manager"` | The title displayed on the window header. |
| `macroList` | `String` | `""` | A string list of **Macro UUIDs** separated by `;`. <br>Example: `Macro.xyz123; Compendium.dnd5e.spells.abc456`. Use ## prefix to create folders (e.g., ## Combat;). |
| `persistent` | `Boolean` | `true` | If `true`, the window remains open after clicking a macro. If `false`, it closes after execution. |
| `settings` | `Object` | `{}` | *Optional.* Override visual settings for this specific window (see `settings` object below). |

**`settings` Object Properties:**

| Property | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `width` | `Number` | `400` | The width of the window in pixels. |
| `fontSize` | `Number` | `16` | Font size for buttons in pixels. |
| `sort` | `Boolean` | `true` | If `true`, macros are sorted alphabetically automatically. |

**Examples:**

**Open a Custom List (Using UUIDs):**
   ```javascript
   MacroManager.Open({
       title: "My Toolkit",
       macroList: "Macro.8d8asd89sa; Compendium.dnd5e.spells.8d8asd89sa;",
       persistent: true,
       settings: {
           width: 300,
           fontSize: 14
       }
   });
   ```

**Using Folders:**
   ```javascript
      MacroManager.Open({
        title: "My Custom Manager",
        macroList: "Compendium.daggerheart-extra-content.macros.Macro.FUXtgmbsROZ9EZ64;Compendium.daggerheart-extra-content.macros.Macro.0MbYehILeRnuPP8u;## Folder 1;Compendium.daggerheart-extra-content.macros.Macro.mu2CD5fN0NvxcqYl;Compendium.daggerheart-extra-content.macros.Macro.zWi79s5QqaZnMMtX;## Folder 2;Compendium.daggerheart-extra-content.macros.Macro.w6dCoSaCPMc41uVn;Compendium.daggerheart-extra-content.macros.Macro.AksCh0ciaGx7BuyA;"
      });
   ```
This code will generate:
<p align="center"><img width="900" src="docs/folderdemo.webp"></p>
