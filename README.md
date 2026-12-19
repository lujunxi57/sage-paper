<h1>
  <img src="https://raw.githubusercontent.com/lujunxi57/sage-paper/main/media/icons/sage-paper.png" width="40" height="40" align="absmiddle" alt="Sage Paper icon">&nbsp; Sage Paper
</h1>

> Warm paper. Soft sage. A touch of forest green.

![Sage Paper — a quiet desk with notebooks, pens, and warm coffee](https://raw.githubusercontent.com/lujunxi57/sage-paper/main/media/illustrations/sage-paper-desk.png)

**Sage Paper** is a quiet pair of light and dark themes for Visual Studio Code, with a palette hand-tuned by **Junxi**. **Sage Paper Light** builds the workbench from warm paper and soft sage surfaces, with forest-green accents that keep focus, navigation, and selections easy to follow. **Sage Paper Dark** is its night-time counterpart: warm moss-and-parchment surfaces, a low-glare moss status bar, and the same green family carried into the syntax palette. Muted plum, rose, gold, and teal bring a considered balance to syntax highlighting.

**Light & dark themes** · **VS Code 1.85+** · **TextMate + semantic highlighting** · **MIT**

## Preview

### Sage Paper Light

![Sage Paper Light — Python and TypeScript workbench](https://raw.githubusercontent.com/lujunxi57/sage-paper/main/media/previews/sage-paper-workbench-light.png)

![Sage Paper Light — integrated terminal and syntax highlighting](https://raw.githubusercontent.com/lujunxi57/sage-paper/main/media/previews/sage-paper-terminal-light.png)

### Sage Paper Dark

![Sage Paper Dark — Python and TypeScript workbench](https://raw.githubusercontent.com/lujunxi57/sage-paper/main/media/previews/sage-paper-workbench-dark.png)

![Sage Paper Dark — integrated terminal and syntax highlighting](https://raw.githubusercontent.com/lujunxi57/sage-paper/main/media/previews/sage-paper-terminal-dark.png)

*Captured in VS Code on macOS with the bundled themes, Menlo, and the same demonstration files in light and dark. Each set shows Python and TypeScript side by side and the integrated terminal with the matching 16-color ANSI palette. Fonts, icons, and editor layout are controlled by VS Code settings.*

## Designed for a calmer workbench

- **Layered light surfaces** — warm paper, pale sage, and soft cream distinguish the editor, sidebar, panels, and floating controls.
- **A dark theme that keeps the green** — warm moss surfaces, parchment text, a low-glare moss status bar, and sage-green accents; the same forest family, tuned for night.
- **Grounded forest accents** — active tabs, focus borders, the cursor, buttons, and the workspace status bar share the same green.
- **A considered syntax palette** — muted plum keywords, rose strings, gold functions, teal variables, and forest-green types.
- **TextMate and semantic tokens** — both themes ship their own TextMate rules and semantic highlighting enabled. Semantic colors depend on the language extension providing tokens.
- **Beyond the editor** — color mappings for the terminal, Git decorations, diffs, diagnostics, search, minimap, notebooks, settings, and chat.
- **A static theme** — no extension runtime, background tasks, telemetry, or network requests.

## Palette

Both themes are self-contained: each ships its own TextMate rules, semantic token colors, and the same set of workbench color keys, with no `include` and no base theme.

### Sage Paper Light

#### Workbench surfaces

| Role | Color | Where it appears |
| --- | --- | --- |
| Warm paper | `#F6F5E9` | Title bar and panels |
| Pale sage | `#F0F1E6` | Editor and terminal |
| Soft sage | `#EBEEE2` | Sidebar, activity bar, and inactive tabs |
| Cream | `#FFFDF4` | Inputs, menus, and floating widgets |
| Deep green | `#243A30` | Main text |
| Forest green | `#206B5C` | Focus, cursor, buttons, and workspace status bar |
| Mist green | `#D5E8D9` | Selections |

#### Syntax roles

| Role | Color |
| --- | --- |
| Comments | `#5B7063` |
| Keywords | `#88436E` |
| Strings | `#A14E53` |
| Numbers and booleans | `#2D7048` |
| Functions and methods | `#82620E` |
| Variables, parameters, and properties | `#246C6B` |
| Types, classes, and interfaces | `#206B5C` |

### Sage Paper Dark

#### Workbench surfaces

| Role | Color | Where it appears |
| --- | --- | --- |
| Warm moss charcoal | `#2A2C23` | Editor, terminal, and active tab |
| Deep moss frame | `#20221B` | Sidebar, activity bar, and inactive tabs |
| Moss panel | `#25271E` | Title bar and panels |
| Parchment card | `#33362B` | Inputs, menus, and floating widgets |
| Parchment text | `#E4DCC8` | Main text |
| Sage leaf green | `#8DB86E` | Focus, cursor, buttons, and badges |
| Deep moss green | `#354C33` | Workspace status bar |
| Moss selection | `#384933` | Selections |

#### Syntax roles

| Role | Color |
| --- | --- |
| Comments | `#969E82` |
| Keywords | `#DD8B72` |
| Strings | `#93C082` |
| Numbers and booleans | `#C79CC8` |
| Functions and methods | `#DFB96E` |
| Variables, parameters, and properties | `#90B5CA` |
| Types, classes, and interfaces | `#70BA9C` |

These are the themes' role mappings. Individual grammar scopes and language-provided semantic tokens may refine them, and the dark theme's 16-color ANSI terminal palette is tuned for its moss background.

## Get started

1. Install [**Sage Paper** from the Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=Junxi.sage-paper-light). For a local VSIX package, use **Extensions → … → Install from VSIX…**.
2. Open the Command Palette with **⌘⇧P** on macOS or **Ctrl+Shift+P** on Windows/Linux.
3. Run **Preferences: Color Theme** and select **Sage Paper Light** or **Sage Paper Dark**.

For the theme picker shortcut, use **⌘K, ⌘T** on macOS or **Ctrl+K, Ctrl+T** on Windows/Linux.

The extension provides one light theme and one dark theme. Your font, icon theme, and editor layout stay configurable independently.

## Credits & license

Palette, workbench colors, and syntax refinements by **Junxi**.

TextMate scope coverage follows Microsoft's **Light+** and **Light (Visual Studio)** conventions; both themes ship their own self-contained rules and include no base theme file.

The editor and terminal previews above are actual VS Code captures.

Released under the **MIT License**. See [LICENSE](https://github.com/lujunxi57/sage-paper/blob/main/LICENSE) and [NOTICE](https://github.com/lujunxi57/sage-paper/blob/main/NOTICE) for licensing and attribution.
