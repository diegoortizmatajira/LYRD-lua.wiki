# Core Features That Improve Your Workflow

[[Home]]


### Smart Editor Basics

**What it does**: Sets up Neovim with sensible defaults that professional
developers expect.

**How it helps you**:

- **Remember where you were**: Automatically returns to the last position when
  you reopen a file
- **See what you're doing**: Highlights the current line so you never lose your
  place
- **Undo forever**: Keeps undo history even after closing files
- **Smart indentation**: Automatically matches the indentation style of your
  project
- **No distractions**: Hides unnecessary UI elements but shows important
  information
- **Clipboard integration**: Copy and paste between Neovim and other
  applications seamlessly

**Real-world benefit**: You spend less time on manual setup and more time
writing code. The editor "just works" the way you expect it to.

### Beautiful and Informative Interface

**What it does**: Provides a modern, clean interface with helpful visual
feedback.

**Components**:

- **Status Line**: Shows important information at a glance (current file, Git
  branch, language server status, errors/warnings)
- **Startup Screen**: Quick access to recent files and common actions when you
  open Neovim
- **Notification System**: Clean, non-intrusive notifications for operations
  (saves, builds, errors)
- **Command Palette**: Beautiful command interface that shows what commands are
  available as you type
- **Floating Terminals**: Pop-up terminals that don't disturb your layout
- **Focus Mode**: Dims everything except the current code block for
  distraction-free coding
- **Inline Color Preview**: Displays color swatches next to hex, RGB, and other
  color values in your code

**How it helps you**:

- **Stay informed**: See Git status, errors, and file information without
  running commands
- **Look professional**: A polished interface makes your work environment more
  enjoyable
- **Reduce cognitive load**: Visual indicators help you understand what's
  happening without reading text
- **Quick access**: The startup screen gets you to your work faster

**Real-world benefit**: You know what's happening in your project at all times
without cluttering your screen. The interface gets out of your way but provides
information when you need it.

### Intelligent Code Assistance

**What it does**: Provides smart code completions, error detection, and code
navigation for all supported languages.

**Features**:

- **Auto-completion**: Suggests functions, variables, and methods as you type
- **Error detection**: Highlights problems in your code as you write
- **Go to definition**: Jump to where a function or variable is defined with one
  keystroke
- **Find references**: See everywhere a function is used in your project
- **Hover documentation**: View function signatures and documentation without
  leaving your editor
- **Code actions**: Get suggestions for fixing problems or improving code
- **Auto-formatting**: Automatically format your code to follow style guidelines
- **Refactoring**: Safely rename variables, extract functions, and reorganize
  code

**How it helps you**:

- **Write code faster**: Completions save typing and reduce typos
- **Catch bugs early**: See errors as you type, not when you run the code
- **Understand code better**: Jump to definitions and see documentation
  instantly
- **Maintain code quality**: Automatic formatting keeps your code clean and
  consistent
- **Refactor confidently**: Change code structure without breaking things

**Real-world benefit**: You write better code faster. The editor acts like a
pair programming partner, catching mistakes and suggesting improvements as you
work.

### Powerful Search and Navigation

**What it does**: Helps you find files, code, and information quickly in large
projects.

**Capabilities**:

- **Fuzzy file finder**: Type part of a filename and instantly see matches
- **Project-wide search**: Find text across all files in your project
- **Code outline**: See the structure of your current file (functions, classes,
  etc.)
- **Symbol search**: Find any function or class in your project by name
- **Recent files**: Quickly reopen files you were just working on
- **Bookmarks**: Mark important locations in your code and jump back to them,
  with visual indicators in the sign column for marks
- **TODO Search**: Find and navigate all TODO, FIXME, HACK, and NOTE comments
  across your project with highlighted annotations
- **Saved Macros**: Save and search recorded macros via Telescope for reuse
  across sessions
- **File browser**: Visual tree of your project structure

**How it helps you**:

- **Navigate large projects**: Find what you need in seconds, not minutes
- **No more memorizing paths**: Fuzzy search means you don't need to remember
  exact filenames
- **Understand structure**: See how your project is organized at a glance
- **Context switching**: Quickly jump between related files
- **Work faster**: Less time searching means more time coding

**Real-world benefit**: In a project with thousands of files, you can find
anything you need in 2-3 keystrokes. No more hunting through directories or
using grep commands.

### Git Integration

**What it does**: Brings Git version control directly into your editor.

**Features**:

- **Visual Git interface**: See and manage your Git repository in a beautiful
  interface
- **Line-by-line change indicators**: See which lines you've modified, added, or
  deleted
- **Blame annotations**: See who wrote each line of code and when
- **Diff viewing**: Compare different versions of your files side-by-side
- **Commit from editor**: Stage changes and create commits without leaving
  Neovim
- **Branch management**: Create, switch, and merge branches visually
- **Conflict resolution**: Resolve merge conflicts with clear visual indicators

**How it helps you**:

- **Stay in flow**: No need to switch to terminal for Git operations
- **Understand changes**: Immediately see what you've modified
- **Track history**: Quickly see who made changes and why
- **Resolve conflicts easily**: Visual tools make merge conflicts less scary
- **Commit more often**: Easy commits encourage better version control habits

**Real-world benefit**: You maintain better version control because it's
effortless. You can review changes, create meaningful commits, and manage
branches without breaking your concentration.

### Testing Made Easy

**What it does**: Runs your tests and shows results directly in your editor.

**Capabilities**:

- **Run individual tests**: Test just the function you're working on
- **Run test files**: Test an entire file with one command
- **Run test suites**: Run all tests in your project
- **Visual test results**: See which tests passed or failed with clear
  indicators
- **Test coverage**: See which parts of your code are tested
- **Watch mode**: Automatically rerun tests when you save files
- **Debug tests**: Step through failing tests to understand why they fail

**Supported test frameworks**:

- Python: pytest, unittest
- JavaScript/TypeScript: Jest, Vitest
- Java: JUnit, TestNG
- Go: go test
- Rust: cargo test
- .NET: VSTest (xUnit, NUnit, MSTest)
- C/C++: CTest/CMake

**How it helps you**:

- **Faster feedback**: See test results immediately after changes
- **Confidence in changes**: Know if your code works before pushing
- **Find bugs faster**: Visual indicators show exactly which tests fail
- **Better coverage**: See untested code and write tests for it
- **TDD workflow**: Write tests and code together seamlessly

**Real-world benefit**: Testing becomes part of your normal workflow instead of
a separate step. You catch bugs earlier and ship more reliable code.

### Debugging

**What it does**: Lets you pause your code, inspect variables, and step through
execution line by line.

**Features**:

- **Breakpoints**: Pause code execution at specific lines
- **Step through code**: Execute one line at a time to understand flow
- **Variable inspection**: See the value of any variable at any point
- **Call stack**: Understand how your code got to the current point
- **Conditional breakpoints**: Pause only when specific conditions are met
- **Debug console**: Run code and commands while debugging
- **Visual debugging**: All debugging tools in a clear, organized interface

**Supported languages**:

- Python (debugpy)
- JavaScript/TypeScript (Node.js debugger)
- Java (java-debug-adapter)
- .NET (netcoredbg)
- Go (delve)
- Kotlin (kotlin-debug-adapter)
- Rust (lldb/codelldb)
- C/C++ (lldb/codelldb)

**How it helps you**:

- **Understand bugs**: See exactly what your code is doing when it fails
- **Fix issues faster**: No more adding print statements everywhere
- **Learn code**: Step through unfamiliar code to understand how it works
- **Catch edge cases**: Use conditional breakpoints to debug rare scenarios
- **Complex debugging**: Handle multi-threaded and asynchronous code

**Real-world benefit**: Debugging that would take hours with print statements
takes minutes with a proper debugger. You understand your code better and fix
bugs with confidence.

### Task Automation

**What it does**: Manages and runs all your project's build, test, and
deployment tasks.

**Capabilities**:

- **VSCode tasks**: Import and run tasks from VS Code's tasks.json
- **Build systems**: Support for Make, Maven, Gradle, Cargo, npm scripts, and
  more
- **Custom tasks**: Define your own tasks for any project-specific needs
- **Task monitoring**: See task output in real-time
- **Task history**: Rerun recent tasks with one command
- **Parallel execution**: Run multiple tasks simultaneously
- **Task templates**: Pre-configured tasks for common operations

**Examples of tasks**:

- Build your project
- Run development servers
- Execute database migrations
- Deploy to staging/production
- Generate documentation
- Run code quality checks
- Clean build artifacts

**How it helps you**:

- **Consistent workflows**: Same task system across all projects
- **No memorizing commands**: Run complex commands with simple shortcuts
- **Automation**: Set up automated workflows for common operations
- **Visibility**: See what's running and monitor progress
- **Efficiency**: Run multiple tasks without opening multiple terminals

**Real-world benefit**: Complex projects with many build steps become
manageable. You can build, test, and deploy with a few keystrokes instead of
typing long commands.

### AI-Powered Development

**What it does**: Integrates AI assistants to help you write, understand, and
improve code.

**AI Provider Options**:

- GitHub Copilot
- Codeium
- TabNine

**AI Chat and Editing** (Avante):

- **Ask questions**: Get explanations about code directly in your editor
- **Smart editing**: AI-powered code edits with visual diff review
- **Generate documentation**: Auto-create comments and documentation
- **Code explanations**: Understand complex code with AI explanations
- **Refactoring suggestions**: Get AI recommendations for improving code
- **Bug fixes**: AI suggests fixes for errors and issues

**CLI AI Tools** (Sidekick):

- **CLI integration**: Use external AI CLI tools (Claude Code, GitHub Copilot
  CLI, etc.) directly from within Neovim
- **Tmux backend**: Runs CLI tools in a Tmux pane alongside your editor
- **Tool selection**: Switch between different CLI AI tools on the fly
- **Send prompts**: Send prompts to CLI AI tools with project context

**Inline Completions**:

- **Code suggestions**: Get AI-powered completions as you type
- **Smart context**: AI understands your project and suggests relevant code
- **Multiple providers**: Switch between Copilot, Codeium, or TabNine

**How it helps you**:

- **Learn faster**: AI explains unfamiliar code and concepts
- **Write faster**: AI suggests entire code blocks, not just completions
- **Better documentation**: Auto-generated docs save time and improve code
  quality
- **Fewer bugs**: AI catches potential issues before they become problems
- **Stay in flow**: Get help without searching documentation or Stack Overflow
- **Use your preferred AI CLI**: Leverage powerful CLI tools like Claude Code
  without leaving Neovim

**Real-world benefit**: Multiple AI integration points — inline completions for
fast coding, Avante for chat-based editing and questions, and Sidekick for full
CLI AI tools — give you the right level of AI assistance for each task.

### Code Snippets and Templates

**What it does**: Provides reusable code templates and file scaffolding.

**Features**:

- **Code snippets**: Quick templates for common code patterns
- **Language-specific snippets**: Optimized snippets for each programming
  language
- **File templates**: Start new files with proper structure
- **Custom snippets**: Create your own templates for repeated code
- **Smart placeholders**: Jump between fillable parts of a template
- **Template browser**: Search and preview available snippets

**Available templates**:

- Python: Classes, Pydantic models, SQLAlchemy models, FastAPI endpoints
- Java: Classes, Records, Interfaces, Enums
- C#: Classes, Interfaces, MediatR handlers
- Go: Structs, Interfaces, Test files
- Vue: Component templates
- Lua: LYRD module templates, LSP settings

**How it helps you**:

- **Consistent code**: Templates ensure you follow patterns correctly
- **Save typing**: Generate boilerplate code instantly
- **Reduce errors**: Templates include correct structure and imports
- **Learn patterns**: Templates show the right way to structure code
- **Custom workflows**: Create templates for your team's patterns

**Real-world benefit**: You spend less time writing repetitive boilerplate and
more time on the unique parts of your application. New files start with the
right structure automatically.

### Container and Cloud Development

**What it does**: Integrates with Docker, Docker Compose, and Kubernetes for
container-based development.

**Docker Features**:

- **Dockerfile support**: Syntax highlighting and language server for
  Dockerfiles
- **Docker Compose**: Full support for compose files with service visualization
  and automatic filetype detection
- **Run services from compose files**: Place your cursor on a service in a
  Docker Compose file and run commands (up, down, start, stop, restart, build,
  pull, logs) directly on that service or the entire compose file
- **Service indicators**: Visual signs in the gutter mark each service defined
  in your compose file
- **Linting**: Catch Dockerfile problems with hadolint (Linux)
- **LazyDocker integration**: Visual Docker management in a terminal UI
- **Quick actions**: Start, stop, and manage containers from your editor

**Kubernetes Features**:

- **Run manifests from the editor**: Apply, delete, describe, create, or diff
  Kubernetes manifests directly from the current file — either the whole file or
  the individual YAML document under the cursor
- **Dry-run support**: Test manifests with client-side or server-side dry-run
  before applying
- **k9s integration**: Full-featured Kubernetes cluster management
- **Helm support**: Work with Helm charts and templates with dedicated filetype
  detection and language server
- **YAML validation**: Ensure your Kubernetes configs are correct
- **Smart filetype detection**: Automatically recognizes manifests in common
  directory patterns (k8s/, kubernetes/, manifests/, deploy/)

**How it helps you**:

- **Faster development**: Manage containers and deployments without leaving your
  editor
- **Run services in place**: Execute Docker Compose commands or apply Kubernetes
  manifests from the file you are editing
- **Catch issues early**: Linting and dry-run prevent deployment problems
- **Visual management**: See your containers and clusters clearly
- **Simplified workflows**: Common Docker/K8s operations are just keystrokes
  away
- **DevOps integration**: Bridge development and deployment seamlessly

**Real-world benefit**: Container-based development becomes as smooth as local
development. You can develop, test, and deploy containerized apps efficiently.
Running a Docker Compose service or applying a Kubernetes manifest is as simple
as triggering the run command on the file you are editing.

### CI/CD Pipeline Support

**What it does**: Provides language server support and linting for CI/CD
pipeline configuration files across major platforms.

**Features**:

- **GitHub Actions**: Language server for workflow files with completions,
  validation, and diagnostics
- **GitLab CI**: Language server for `.gitlab-ci.yml` with schema validation and
  autocompletion
- **Azure Pipelines**: Language server for Azure DevOps pipeline YAML files
- **Actionlint**: Linting for GitHub Actions workflow files to catch common
  mistakes
- **Custom filetype detection**: Automatic recognition of `.gitlab-ci.yml` as a
  GitLab CI file

**How it helps you**:

- **Catch errors early**: Validate pipeline configs before pushing
- **Faster authoring**: Autocompletion for pipeline-specific syntax and keywords
- **Multi-platform**: Work with GitHub, GitLab, and Azure pipelines in the same
  editor
- **Less context switching**: No need to check documentation for correct syntax

**Real-world benefit**: Writing and maintaining CI/CD pipelines becomes much
faster and less error-prone. You get instant feedback on syntax issues and
schema violations without waiting for a pipeline run to fail.

### Interactive Programming (REPL)

**What it does**: Lets you run code interactively and see results immediately.

**Features**:

- **Language REPLs**: Interactive shells for supported languages
- **Code execution**: Send code from your editor to the REPL
- **Jupyter notebooks**: Work with notebooks directly in Neovim
- **Cell-based execution**: Run code in chunks like Jupyter
- **Variable inspection**: See values of variables after execution
- **Plot visualization**: View charts and graphs from your code

**Supported**:

- Python (IPython, Jupyter)
- JavaScript/Node.js
- And more...

**How it helps you**:

- **Rapid experimentation**: Try ideas instantly without full program runs
- **Interactive debugging**: Test functions and see results immediately
- **Data science**: Work with data and visualizations interactively
- **Learning**: Experiment with new libraries and features
- **Prototyping**: Build and test ideas quickly

**Real-world benefit**: Perfect for data science, scientific computing, and
learning new technologies. You get instant feedback on your code without context
switching.

### REST API Testing

**What it does**: Test HTTP APIs directly from your editor without external
tools.

**Features**:

- **HTTP client**: Send requests to APIs and see responses
- **Request builder**: Define requests in simple text format
- **Variable support**: Use variables for API keys, endpoints, etc.
- **Response viewing**: See formatted JSON, XML, and other responses
- **Save requests**: Keep a library of API requests in your project
- **Environment support**: Switch between dev, staging, and production

**How it helps you**:

- **No Postman needed**: Test APIs without leaving your editor
- **Version control**: Save API requests in Git with your code
- **Faster testing**: Quick iterations when developing APIs
- **Documentation**: API requests serve as examples in your codebase
- **Team sharing**: Share API requests with your team

**Real-world benefit**: API development becomes faster because you can write
code and test it immediately in the same window. Your API requests become
documentation.

### Database Management

**What it does**: Connect to databases, run queries, and manage data from your
editor.

**Features**:

- **Database connections**: Connect to PostgreSQL, MySQL, SQLite, MongoDB, and
  more
- **Query execution**: Run SQL queries and see results
- **Table browsing**: View database structure and data
- **Result formatting**: See query results in easy-to-read tables
- **Query history**: Review and rerun previous queries
- **Multiple connections**: Switch between different databases

**How it helps you**:

- **No separate tools**: Manage databases without leaving your editor
- **Faster development**: Write code and test database queries together
- **Query prototyping**: Test queries before putting them in code
- **Data inspection**: Quickly check database state while debugging
- **Learning SQL**: Experiment with queries and see results immediately

**Real-world benefit**: Database work integrates into your normal workflow. You
can develop features that touch the database without constantly switching
between tools.

### Grammar Checking

**What it does**: Checks your writing for grammar and style issues directly in
the editor.

**Features**:

- **Harper LS**: Fast, privacy-focused grammar checker that runs locally
- **Inline diagnostics**: See grammar issues highlighted as you write
- **Code actions**: Quick fixes for common grammar mistakes
- **Works everywhere**: Checks comments, strings, markdown, and documentation

**How it helps you**:

- **Better documentation**: Catch grammar issues in comments and docs
- **Professional communication**: Write cleaner commit messages and README files
- **No external services**: Everything runs locally for privacy and speed

**Real-world benefit**: Your documentation, comments, and written content are
polished without needing to copy text into an external grammar tool.

### Static Website Development

**What it does**: Integrates with Hugo for static site generation workflows.

**Features**:

- **Hugo integration**: Build, serve, and manage Hugo sites from your editor
- **Task templates**: Pre-configured Overseer tasks for common Hugo operations
- **Live preview**: Start the Hugo development server and preview changes

**How it helps you**:

- **Streamlined workflow**: Manage your static site without leaving the editor
- **Quick iterations**: Build and preview changes with keyboard shortcuts
- **Content creation**: Write and publish blog posts efficiently

**Real-world benefit**: Static site development becomes as smooth as any other
project type, with all Hugo commands accessible from your editor.

### Internationalization (i18n)

**What it does**: Provides inline translation status and diagnostics for
internationalized web applications.

**Features**:

- **Inline translation preview**: See translated text directly in your code as
  virtual text annotations
- **Primary language display**: Shows the primary language value next to
  translation keys
- **Auto-hover**: Automatically displays translation details when your cursor
  rests on a key
- **Translation diagnostics**: Compare translations against the primary language
  to find missing or outdated entries

**How it helps you**:

- **Stay in context**: See translations without switching to JSON files or
  external tools
- **Catch missing translations**: Identify gaps in your translation coverage
  early
- **Faster development**: No need to cross-reference translation files manually
- **Better quality**: Ensure all languages are complete before shipping

**Real-world benefit**: Managing translations in multi-language web applications
becomes much less error-prone. You see the actual translated text right next to
the keys in your code, catching issues before they reach users.

### Development Server

**What it does**: Starts a local development server for previewing web projects
directly from your editor.

**Features**:

- **Live reload**: Uses live-server for automatic browser refresh on file
  changes
- **Configurable port**: Choose which port to serve on (defaults to 3000)
- **Custom folder**: Serve any directory, not just the project root
- **Task integration**: Runs as an Overseer task with real-time output
- **Server exposure**: Expose local servers to the internet via ngrok tunnels
  for sharing or testing on other devices
- **Environment variables**: Load and inspect `.env` files directly from the
  editor

**How it helps you**:

- **Quick previews**: Launch a dev server without leaving Neovim
- **Flexible setup**: Serve any folder on any port
- **Live feedback**: See changes in your browser instantly as you edit
- **Share instantly**: Expose your local server for external access with one
  command

**Real-world benefit**: Frontend and static site development becomes faster.
Start a live-reloading server with a single keybinding and iterate on your HTML,
CSS, and JavaScript with immediate visual feedback.

### Secret Scanning

**What it does**: Scans your project for accidentally committed secrets,
credentials, and API keys using TruffleHog.

**Features**:

- **Filesystem scanning**: Scans the current working directory for secrets using
  TruffleHog's filesystem mode
- **Diagnostics integration**: Results appear as Neovim diagnostics, allowing
  you to jump between findings with quickfix navigation
- **Verified vs unverified**: Each finding indicates whether the secret was
  verified as active or just a potential match
- **Detector details**: Shows which type of secret was detected (e.g., AWS keys,
  GitHub tokens, private keys) along with a redacted preview
- **Task integration**: Runs as an Overseer task with real-time output and
  auto-closes when the scan completes

**How it helps you**:

- **Catch leaks early**: Find secrets before they reach a public repository
- **Quick navigation**: Jump directly to the file and line containing the secret
- **Non-blocking**: The scan runs in the background so you can keep working

**Real-world benefit**: Prevent credential leaks by scanning your codebase from
within your editor. One keybinding triggers a full scan, and results land in
your diagnostics list so you can fix them immediately.

### Tmux Integration

**What it does**: Seamless navigation and window management between Neovim and
Tmux.

**Features**:

- **Unified navigation**: Move between Neovim splits and Tmux panes with the
  same keys
- **Smart resizing**: Resize Neovim and Tmux panes consistently
- **Terminal workflow**: Combine Neovim with terminal-based tools naturally

**How it helps you**:

- **No context switching**: Navigate between editor and terminal seamlessly
- **Muscle memory**: Same key bindings work in both Neovim and Tmux
- **Efficient layout**: Use Tmux panes alongside Neovim splits naturally

**Real-world benefit**: If you use Tmux, the boundary between your editor and
terminal disappears. Navigation feels like one unified environment.

### Media and Images

**What it does**: Embed and manage images directly from your editor.

**Features**:

- **Image embedding**: Paste images from clipboard into your documents
- **Format support**: Works with PNG, JPG, and other common formats
- **Markdown integration**: Automatically creates proper image references

**How it helps you**:

- **Quick documentation**: Add screenshots to docs without leaving the editor
- **Streamlined workflow**: Paste images directly instead of manual file
  management

**Real-world benefit**: Adding visual content to documentation becomes as simple
as taking a screenshot and pasting it.

### Neovide Support

**What it does**: Optimizes the experience when running Neovim inside the
Neovide GUI client.

**Features**:

- **Font configuration**: Proper font settings for the GUI environment
- **Smooth animations**: Cursor and scroll animations tuned for Neovide
- **GUI-specific settings**: Transparency, padding, and visual polish

**Real-world benefit**: If you prefer a graphical Neovim experience, LYRD
automatically detects Neovide and applies appropriate settings.

### VSCode Compatibility

**What it does**: Provides a compatibility mode for running LYRD layers inside
VSCode's Neovim extension.

**Features**:

- **Selective layer loading**: Only loads layers marked as `vscode_compatible`
- **Shared keybindings**: Keep your muscle memory across both environments
- **Lightweight mode**: Skips plugins that conflict with VSCode features

**Real-world benefit**: Use your familiar Neovim keybindings and motions inside
VSCode when needed, without breaking either environment.
