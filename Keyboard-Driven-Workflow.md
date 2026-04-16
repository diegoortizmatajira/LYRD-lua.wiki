# Keyboard-Driven Workflow

[[Home]]


LYRD is designed for developers who want to keep their hands on the keyboard.
Mouse usage is optional - everything can be done with keyboard shortcuts.

**Why keyboard shortcuts matter**:

- **Speed**: Keyboard shortcuts are faster than reaching for the mouse
- **Flow**: Stay focused on your code without breaking concentration
- **Ergonomics**: Less mouse usage means less wrist strain
- **Productivity**: Professional developers using keyboard shortcuts are
  measurably faster

**How LYRD makes shortcuts easy**:

1. **Two Main Leaders**:
   - **`,` (comma)** - Main leader for quick actions and panels
   - **`<Space>`** - Secondary leader for organized feature menus

2. **Logical Grouping**: Shortcuts are organized by purpose under `<Space>`:
   - `<Space>b` - **B**uffer operations (save, close, split)
   - `<Space>c` - **C**ode actions (run, build, format, generate)
   - `<Space>d` - **D**ebugging (start, breakpoints, step through)
   - `<Space>g` - **G**it operations (status, commit, diff, blame)
   - `<Space>s` - **S**earch (files, text, symbols, commands)
   - `<Space>t` - **T**esting (run tests, coverage, debug tests)
   - `<Space>r` - **R**un tasks and REPL

3. **Quick Access with `,`**: Common operations without menu navigation:
   - `,f` - Format current buffer
   - `,x` - Run code selection
   - `,X` - Run entire file
   - `,c` - Close buffer
   - `,[` and `,]` - Navigate between buffers
   - `,<Space>` - Clear search highlights

4. **Function Keys**: Standard IDE-style shortcuts:
   - `F2` - Toggle file tree
   - `F3` - Show test summary
   - `F4` - View code outline
   - `F5` - Start/continue debugging
   - `F9` - Toggle breakpoint
   - `F10` - Debug step over
   - `F11` - Debug step into
   - `F12` - Debug step out

5. **Quick Search**: Direct shortcuts for common searches:
   - `<Ctrl-p>` - Find files (fuzzy search)
   - `<Ctrl-t>` - Search in files (live grep)
   - `<Ctrl-f>` - Resume last search

6. **LSP Navigation**: Quick code intelligence shortcuts:
   - `gd` - Go to definition
   - `gr` - Find references
   - `gi` - Go to implementation
   - `gt` - Go to type definition
   - `K` - Show hover documentation
   - `<Alt-Enter>` or `<Ctrl-.>` - Code actions
   - `<Ctrl-r><Ctrl-r>` - Rename symbol

7. **Discoverable**: Built-in helper shows available shortcuts
   - Press leader key (`,` or `<Space>`) and wait a moment
   - A popup shows all available shortcuts and what they do
   - No need to memorize everything at once
   - Learn gradually as you use features

8. **Consistent Across Languages**: Same shortcuts work in all languages
   - `<Space>cx` always runs your code
   - `<Space>tt` always runs tests
   - `<Space>bf` always formats code
   - Learn once, use everywhere

**Example workflow** (finding and editing a function):

1. `<Ctrl-p>` - Open file finder (or `<Space>s.`)
2. Type part of filename
3. `Enter` - Open file
4. `<Space>so` - Find symbol in file
5. Type function name
6. `Enter` - Jump to function
7. Make your edits
8. `,f` - Format code
9. `<Space>tt` - Run tests
10. `<Space>gs` - Check Git status

All of this takes seconds and never requires moving your hands from the
keyboard.

For a detailed list of commands with their corresponding keybindings see
[LYRD Commands Reference](/docs/commands.md).

**Learning curve**: Don't worry about memorizing everything at once. The
built-in helper (which-key) shows you what shortcuts are available. Start with
the basics:

- `<Ctrl-p>` or `<Space>s.` - Find files
- `<Ctrl-t>` or `<Space>s/` - Search in files
- `<Space>cx` - Run code
- `<Space>tt` - Run tests
- `<Space>gs` - Git status

As you work, you'll naturally discover and learn more shortcuts. Press `<Space>`
or `,` and pause to see what's available!
