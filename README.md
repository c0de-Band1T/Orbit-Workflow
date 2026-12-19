<div align="center">

# Orbit Workflow

**Your goals, projects and tasks as a living 3D mind map.**

One goal sits at the center. Projects orbit around it, tasks branch off the projects, and every branch fills its progress ring as you get things done.

![Orbit Workflow in the Notebook theme](docs/theme-notebook.jpg)

**[▶ Try it live](https://c0de-band1t.github.io/Orbit-Workflow/)**

`Single HTML file` · `No build step` · `No dependencies` · `Works offline`

</div>

---

## Why Orbit Workflow

To-do lists are flat, but plans aren't. Orbit Workflow shows how your work connects: which project a task serves, what is blocked, and how far along each branch is. You can see it all on one screen, rotate it in 3D, or flatten it to 2D when you want to get things done.

## Features

- **Mind map with unlimited depth.** Goal → projects → tasks → subtasks, as deep as you need.
- **3D and 2D views.** Orbit the map in 3D, or flatten it for focused work. The switch is animated.
- **Five hand-crafted themes.** Deep space, Notebook, Pastel, Deep ocean and Firefly forest. Each one has its own nodes, lines, fonts and animated background.
- **Status, priority, due dates and notes** on every node.
- **Progress rings.** Each node with subtasks shows how much of its branch is done.
- **Living details.** In-progress tasks pulse, light travels along the branches you're working on, and finished tasks get crossed out.
- **Move anything.** Drag a node anywhere on the canvas. Its subtasks move with it and the lines stay connected.
- **Brain dump.** Paste a messy list, and indented lines become subtasks.
- **Next up.** A focus list of open tasks: in-progress first, then priority, then due date.
- **Search, fold and undo.** Find any task, fold a branch to hide it, and undo up to 60 steps.
- **Export as text.** Copies the whole map as a clean outline you can paste anywhere.
- **Works on phones.** Touch rotate, pinch to zoom, press and hold to move a node, and a bottom-sheet editor.

## Themes

| Deep space | Notebook | Pastel |
|:--:|:--:|:--:|
| ![Deep space](docs/theme-space.jpg) | ![Notebook](docs/theme-notebook.jpg) | ![Pastel](docs/theme-pastel.jpg) |
| **Deep ocean** | **Firefly forest** | **Details panel** |
| ![Deep ocean](docs/theme-ocean.jpg) | ![Firefly forest](docs/theme-forest.jpg) | ![Details panel](docs/details-panel.jpg) |

## Getting started

Orbit Workflow is a single file. There is nothing to install.

```bash
git clone https://github.com/c0de-Band1T/Orbit-Workflow.git
cd Orbit-Workflow
open index.html        # macOS, or just double-click the file
```

Your map is saved in your browser automatically.

**Or just use it online:** [c0de-band1t.github.io/Orbit-Workflow](https://c0de-band1t.github.io/Orbit-Workflow/)

**Host your own copy for free:** fork the repo, then go to **Settings → Pages** and deploy from `main`.

> **Note:** your map is stored in your browser's local storage. Use **Copy** to export a text backup now and then, and remember that clearing site data erases the map.

## How to use

1. **Create your center.** Name it after the one big goal, a year, or yourself.
2. **Brain dump.** Press **Brain dump** and write everything down. Indent a line (two spaces or a tab) to make it a subtask of the line above it.
3. **Organize.** Click any node to rename it, set a status (*To do · Doing · Done · Parked*), a priority, a due date and notes.
4. **Focus.** Open **Next up** to see what to work on now.
5. **Arrange.** Drag nodes wherever they make sense to you, and fold the branches you aren't working on.

### Controls

| Action | Mouse / keyboard | Touch |
|---|---|---|
| Open a node | Click | Tap |
| Rotate (3D) | Drag | Drag |
| Pan | Right-drag or Shift + drag | Two-finger drag |
| Zoom | Scroll | Pinch |
| Move a node | **Shift + right-drag** the node | Press and hold, then drag |
| Fold or unfold a branch | Double-click | Collapse button |
| Add a subtask | `Tab` with a node selected | Subtask field |
| Delete selected | `Delete` / `Backspace` | Delete button |
| Undo | `Ctrl/⌘ + Z` | Undo button |
| Search | `/` | Search field |
| Fit to screen | `F` | Fit button |
| Next theme | `T` | Theme button |
| Close panel | `Esc` | × |

## Built with

- **Vanilla JavaScript.** No framework and no build tools.
- **HTML Canvas 2D** with a hand-written 3D projection: perspective, yaw/pitch camera, depth sorting.
- **Radial tree layout** that gives each branch space according to how many tasks it holds.
- **Google Fonts:** Sora, Manrope, Kalam, Fredoka and Fraunces.

## Project structure

```
Orbit-Workflow/
├── index.html      # the whole app: markup, styles and logic
├── docs/           # screenshots used in this README
├── LICENSE
└── README.md
```

## Author

Designed and built by **[@c0de-Band1T](https://github.com/c0de-Band1T)**.

## License

Released under the [MIT License](LICENSE).
