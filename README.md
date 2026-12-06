# Visual Basic 6.0 — Single-File HTML Edition

A self-contained, zero-dependency, single-file HTML recreation of **Microsoft Visual Basic 6.0** — the last simple version before all the .NET bloat — complete with a drag-and-drop Form Designer, Properties Inspector, Project Explorer, Syntax-Highlighted Code Editor, Immediate Console, async VB6 Interpreter, real `.vbp`/`.frm`/`.bas` project support, standalone HTML export, and switchable **Modern Dark** & **Classic VB6 (Win98)** themes.

Just open `vb6.html` directly in any modern browser. No server, no build tools, no npm packages.

---

## Screenshots

### Modern Neutral Dark Theme
![Visual Basic 6.0 Single-File HTML — Modern Dark Theme](./screenshot-dark.png)

### Classic VB6 (Windows 98) Theme
![Visual Basic 6.0 Single-File HTML — Classic VB6 Theme](./screenshot-retro.png)

---

## Features

- **Single-File & Zero Dependencies**: Everything (IDE UI, Form Designer, Code Editor, VB6 parser/interpreter, runtime, and ZIP packager) lives inside [`vb6.html`](./vb6.html).
- **Switchable Themes**: Toggle live between **Modern Dark** (neutral charcoal) and **Classic VB6 (Win98)** via the menu bar button or `View → Theme`. You can also link directly with `?theme=dark` or `?theme=retro`.
- **Drag-and-Drop Form Designer**:
  - 15 classic VB6 controls: `Label`, `TextBox`, `CommandButton`, `CheckBox`, `OptionButton`, `Frame`, `ListBox`, `ComboBox`, `HScrollBar`, `VScrollBar`, `Timer`, `Shape`, `Line`, `PictureBox`, and `Image`.
  - Draw-to-create or double-click a Toolbox icon to drop onto the Form, 8px snap-to-grid, 8 resize handles, rubberband multi-select, undo/redo, copy/paste, and arrow-key nudging.
  - Double-click any control (or the Form) to jump straight into its event stub in the Code Editor.
- **VB6 Code Editor & Immediate Window**:
  - Object & Procedure/Event dropdowns, live VB6 syntax highlighting, line numbers, and `F7` / `Shift+F7` view toggling.
  - Interactive **Immediate Window** (`Ctrl+G`) for `Debug.Print` output and live `? expression` evaluation.
- **Real Async VB6 Interpreter & Live Runtime (`F5`)**:
  - Supports `Option Explicit`, `Dim` / `ReDim [Preserve]`, `Const`, `Type ... End Type`, `Sub` / `Function`, `If / ElseIf / Else`, `Select Case`, `For / Next`, `For Each`, `Do While/Until ... Loop`, `While ... Wend`, `With`, `On Error Resume Next / GoTo`, `DoEvents`, `Beep`, `Form2.Show`, and `Unload Me`.
  - Blocking `MsgBox` (with classic icons & button flags) and `InputBox` modals, `PictureBox` canvas drawing (`Cls`, `Line`, `Circle`, `PSet`, `Print`), and live `Timer` controls.
  - Standard VB6 built-ins: `RGB`, `QBColor`, `Format`, `Split`, `Join`, `Left`, `Right`, `Mid`, `InStr`, `Replace`, `Trim`, `UCase`, `LCase`, `Val`, `Hex`, `Rnd`, `Now`, `Date`, `Time`, `Timer`, and `vb*` constants.
- **Open & Save Real VB6 Projects (`.vbp`, `.frm`, `.bas`)**:
  - Open real Visual Basic 6.0 files via `File → Open VB6 Files` (`Ctrl+O`), `File → Open VB6 Project Folder`, or drag-and-drop directly onto the window.
  - Handles real `VERSION 5.00` `.frm` files with **Twips ↔ Pixels** conversion, nested `Frame`/`PictureBox` controls, `BeginProperty Font` blocks, `&H00BBGGRR&` hex colors, `&H8000000F&` system colors, and `Attribute VB_Name` headers.
  - Save real VB6 projects as a `.zip` archive (`.vbp` + `.frm` + `.bas`), directly to a local folder, or export individual `.frm`/`.bas` files.
- **"Make Project1.html (EXE)..."**: Compiles your forms, code, and embedded VB6 runtime into its own standalone single-file HTML app.
- **6 Built-in Sample Projects** (`File → Open Sample Project`):
  - *Standard EXE (Blank)*, *Hello Greeter*, *VB6 Calculator*, *Digital Clock & Stopwatch*, *VB6 Paint Pad*, *RGB Color Mixer*, and *Bouncing Balls*.

---

## Getting Started

1. Download or clone this repository.
2. Double-click [`vb6.html`](./vb6.html) to open it in Chrome, Edge, Firefox, or Safari.
3. Press **`F5`** to run the loaded sample project, or drag controls from the Toolbox and double-click them to write VB6 code.

---

## Keyboard Shortcuts

| Shortcut | Action |
| --- | --- |
| `F5` | Run project |
| `Esc` | Stop running project |
| `F7` | View Code |
| `Shift+F7` | View Form Designer |
| `Ctrl+G` | Toggle Immediate Window |
| `Ctrl+O` | Open real VB6 files (`.vbp` / `.frm` / `.bas`) |
| `Ctrl+S` | Save project to browser storage |
| `Ctrl+N` | New / Sample project dialog |
| `F1` | VB6 Language Reference |
| `Arrow Keys` / `Shift+Arrows` | Nudge / resize selected controls |
