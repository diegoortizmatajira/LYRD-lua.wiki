# TUI Panels and Sidebars

[[Home]]


LYRD provides a set of integrated TUI panels that give you an IDE-like layout
entirely within the terminal. Each panel can be toggled independently and
coexists with your editing buffers.

### File Tree

![File Tree Panel](docs/images/file-tree-panel.png)

**Plugin**: nvim-tree.lua **Layer**: `layers/filetree.lua`

A sidebar file tree that shows your project structure with Git status
indicators, diagnostics, and bookmarks in the sign column.

- Positioned on the right side with 60-character default width
- Git status glyphs (unstaged, staged, unmerged, renamed, untracked, deleted,
  ignored) shown inline next to each file
- Diagnostics icons (error, warning, info, hint) in the sign column
- Indent guides with tree-line characters
- Filters out `.git`, `node_modules`, `bin`, `obj` by default
- Opens the file and closes the tree on selection

### File Explorer

![File Explorer](docs/images/file-explorer.png)

**Plugins**: tfm.nvim (yazi backend), oil.nvim **Layer**: `layers/filetree.lua`

Two alternative file browsing modes that complement the file tree.

**yazi** opens as a floating terminal with full file management capabilities —
rename, move, copy, delete — using the yazi TUI. Selected files open in the
current window, a split, or a new tab.

**oil.nvim** opens the current directory as an editable buffer. Rename files by
editing their names, delete by removing lines, and create new files by typing
new entries. Changes are applied when you save the buffer.

### Git UI

![LazyGit](docs/images/lazy-git.png)
![Git Status Panel](docs/images/git-status-panel.png)

**Plugins**: lazygit.nvim, neogit, diffview.nvim, gitsigns.nvim, blame.nvim,
git-conflict.nvim, octo.nvim, worktrees.nvim **Layer**: `layers/git.lua`

A comprehensive Git interface combining multiple tools:

- **LazyGit** — full-featured Git TUI in a floating terminal for staging,
  committing, branching, rebasing, and more
- **Neogit** — a Magit-inspired status buffer for staging hunks, committing, and
  pushing without leaving Neovim
- **Diffview** — side-by-side diff viewer for file history, merge conflicts, and
  commit comparisons
- **Gitsigns** — gutter indicators showing added, changed, and deleted lines
- **Blame** — toggle line-by-line Git blame annotations
- **Git Conflict** — visual merge conflict resolution with choose-ours,
  choose-theirs, and choose-both actions
- **Octo** — GitHub issues and pull request management
- **Worktrees** — Git worktree creation and switching

Also includes Git Flow commands for feature, release, and hotfix branch
workflows.

### Git Graph

![Git Graph](docs/images/git-chart.png)

**Plugin**: External `tig` TUI **Layer**: `layers/git.lua`

A text-based Git history graph viewer. Opens `tig` — a ncurses-based Git
repository browser — in a floating terminal window. Provides a scrollable commit
graph with branch topology, commit details, and diff viewing.

LazyGit also includes an integrated commit graph accessible from its own UI.

**Requires**: `tig` installed on the system.

### Test Sidebar

![Test Sidebar](docs/images/tests-panel.png)

**Plugin**: neotest **Layer**: `layers/test.lua`

A sidebar panel that displays test results in a hierarchical tree — organized by
file, suite, and individual test. Shows pass/fail status with icons and allows
jumping to failing tests.

- Run individual tests, files, or the entire suite from the sidebar
- Debug failing tests with DAP integration
- View test output in a dedicated panel
- Toggle coverage display with nvim-coverage
- Adapters for Python, Go, Rust, Java, .NET, C++, Lua, JavaScript (Jest, Vitest)

### Tasks Panel (Overseer)

![Overseer Panel](docs/images/overseer-panel.png)

**Plugin**: overseer.nvim **Layer**: `layers/tasks.lua`

A bottom dock panel that shows running and completed tasks — builds, test runs,
dev servers, and custom commands. Each task displays its status, output, and
elapsed time.

- Docked at the bottom with configurable height (default 25 lines)
- Imports tasks from `.vscode/tasks.json`
- Integrates with neotest (test runs appear as tasks) and DAP (debug sessions)
- Task output viewable inline or in a quickfix list
- Custom task templates for Python, Java (Maven, Gradle), and .NET (Cake)

### Debugging UI

![Debugging Panels](docs/images/debug-panels.png)

**Plugin**: nvim-dap-ui **Layer**: `layers/debug.lua`

A multi-panel debugging interface that opens automatically when a debug session
starts and closes when it ends. Organizes debugging information into two layout
groups:

- **Bottom panels**: Scopes (local/global variables and their values) and
  Watches (user-defined watch expressions)
- **Right panels**: Stack traces, breakpoints list, debug REPL (interactive
  evaluation), and console output

The UI includes playback controls (continue, step over, step into, step out,
terminate) displayed in the REPL element. Variables can be expanded to inspect
nested structures, and the REPL accepts arbitrary expressions for evaluation
during a paused session. Virtual text annotations from nvim-dap-virtual-text
show variable values inline next to the source code.

### Database Sidebar

![Database Panel](docs/images/database-panel.png)

**Plugin**: db-cli-adapter.nvim **Layer**: `layers/lang/sql.lua`

A sidebar for browsing database connections, schemas, tables, views, and their
fields. Query results are displayed in a separate output panel with CSV
formatting and Excel-like navigation.

- Browse connections, schemas, tables, views, and columns in a tree sidebar
- Execute queries from the buffer or at cursor position
- CSV-formatted output with field-level navigation (Tab/Shift-Tab between
  fields, Enter/Shift-Enter between rows)
- Connection switching and management
- Current database connection shown in the status line

### Code Outline

![Code Outline](docs/images/outline-panel.png)

**Plugin**: aerial.nvim **Layer**: `layers/telescope.lua`

A sidebar that displays the structure of the current file — functions, classes,
methods, variables, and other symbols — in a navigable tree. Selecting an entry
jumps to its location in the source. The outline updates as you edit and closes
on selection by default. Positioned on the right side of the editor. Also
integrates with Telescope for fuzzy symbol search across the document.

### Search and Replace in Files

![Search and Replace](docs/images/replace-in-files-panel.png)

**Plugin**: grug-far.nvim **Layer**: `layers/lyrd-ui.lua`

A search-and-replace panel that opens as a split with live preview of matches
and replacements across your project or within the current file.

- Live preview of all matches and replacements before applying
- Regex support
- Scope to current file or entire project
- Path filtering

### Diagnostics Panel

**Plugin**: trouble.nvim **Layer**: `layers/lsp.lua`

A structured list of all diagnostics (errors, warnings, info, hints) for the
current buffer or the entire workspace. Replaces the default location list with
a filterable, navigable panel.

- Filter by current buffer or entire workspace
- Sorted by severity (errors first)
- Jump to diagnostic location on selection
- Virtual diagnostic lines toggle for inline multi-line diagnostic display
- Telescope integration for fuzzy searching diagnostics

### Quickfix List

**Plugin**: trouble.nvim **Layer**: `layers/lsp.lua`

An enhanced quickfix list powered by Trouble, providing a structured and
navigable view of quickfix entries. Auto-populated by LSP diagnostics, build
errors, search results, and task output.

### Integrated Terminal

**Plugin**: toggleterm.nvim **Layer**: `layers/lyrd-ui.lua`

A terminal emulator embedded in Neovim that can be toggled open and closed
without losing session state. Supports multiple terminal instances that can be
listed and switched between. Also serves as the backend for floating terminal
applications like LazyGit, lazydocker, k9s, and tig.

### AI Chat Panel

![AI Chat Panel](docs/images/ai-panel.png)

**Plugin**: avante.nvim **Layer**: `layers/ai-dev.lua`

A toggleable sidebar for AI-assisted development. Supports asking questions
about code, requesting edits with visual diff review, generating documentation,
and getting refactoring suggestions. Works with GitHub Copilot, and other AI
providers. The panel shows a conversation history and can apply suggested
changes directly to your buffers.

### REPL Panel

**Plugins**: iron.nvim, NotebookNavigator.nvim, molten-nvim **Layer**:
`layers/repl.lua`

A horizontal split panel that hosts an interactive REPL session. Supports
sending code from the editor to the REPL for immediate execution. Includes
notebook-style cell navigation and execution — define cells with comment
markers, run them individually or in sequence, and move cells up or down.
Currently supports Python (IPython/Python) with Jupyter notebook integration via
jupytext.

### REST Client

**Plugin**: kulala.nvim **Layer**: `layers/rest.lua`

A response viewer panel for HTTP requests. Write requests in `.http` or `.rest`
files and execute them to see formatted responses including headers, body, and
statistics. Supports environment variables via `http-client.env.json` files,
request inspection, curl import/export, and a scratchpad for quick one-off
requests.

### Containers and Kubernetes

**Plugins**: lazydocker (external), k9s (external) **Layers**:
`layers/docker.lua`, `layers/kubernetes.lua`

Floating terminal panels that launch external TUI tools for container and
cluster management:

- **lazydocker** — visual Docker container, image, volume, and compose
  management with logs, stats, and lifecycle controls
- **k9s** — full-featured Kubernetes cluster browser for pods, deployments,
  services, and logs

Both tools run inside Neovim's floating terminal and can be toggled without
losing state.

**Requires**: `lazydocker` and/or `k9s` installed on the system.

### Focus Mode

**Plugin**: twilight.nvim **Layer**: `layers/lyrd-ui.lua`

A toggle that dims all code outside the current context (function, block, or
paragraph), drawing attention to the section you are actively editing. Useful
for reducing visual noise when working in large files.

### Local Configuration

![Local Configuration](docs/images/local-settings-dialog.png)

**Module**: `shared/ui/local_config.lua`

A floating window for toggling which LYRD layers are active. Opens a checklist
of all skippable layers — toggle a layer on or off, then save to apply. Changes
are written to `~/.local/share/nvim/lyrd/lyrd-local.lua` and take effect after
restarting Neovim.

- Centered floating window (50% width) listing all skippable layers
- Visual toggle indicators
- Excludes core unskippable layers (LSP, Debug, Test, UI, Commands, Keyboard)
