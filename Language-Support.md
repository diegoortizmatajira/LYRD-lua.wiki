# Language Support

[[Home]]


LYRD provides comprehensive support for many programming languages. Each
language layer includes everything you need: syntax highlighting, code
completion, error detection, formatting, debugging, and testing.

### Python

**What you get**:

- **Language Servers**: Basedpyright/Pyright (type checking) and Ruff (fast
  linting and formatting)
- **Virtual Environments**: Automatic detection and switching between Python
  environments
- **Testing**: Run pytest and unittest tests with visual results
- **Debugging**: Full debugging support with breakpoints and variable inspection
- **Jupyter Notebooks**: Work with notebooks directly in Neovim
- **REPL**: Interactive Python/IPython shell for experimentation
- **Package Management**: Integration with uv for fast package management
- **Code Quality**: Pylint integration with customizable rules

**How it helps you**:

- Develop Django, Flask, FastAPI applications with full IDE support
- Data science work with Jupyter integration
- Catch type errors before running code
- Fast, accurate code completions
- Instant feedback on code quality

**Perfect for**: Web development, data science, scripting, automation, machine
learning

### JavaScript/TypeScript and Web Development

**What you get**:

- **Language Servers**: VTSLS for TypeScript/JavaScript, Vue Language Server,
  Angular LS
- **Frameworks**: First-class support for React, Vue, Angular, and Svelte
- **Testing**: Jest and Vitest test runners with visual results
- **Debugging**: Debug Node.js and browser code
- **Formatting**: Prettier integration for consistent code style
- **Package Management**: npm, yarn, pnpm support
- **HTML/CSS**: Emmet support for rapid HTML writing
- **Auto-tags**: Automatic closing tags for HTML/JSX
- **Internationalization**: Inline translation previews and diagnostics via
  i18n-status
- **Development Server**: Start a live-reloading local server for previewing web
  projects

**How it helps you**:

- Build modern web applications with full TypeScript support
- Instant error detection catches bugs as you type
- Component-based development with framework-specific tools
- Fast refactoring across multiple files
- Test-driven development with visual test runners
- See translations inline and catch missing i18n keys early
- Preview web projects with live reload without leaving Neovim

**Perfect for**: Frontend development, full-stack JavaScript, Node.js
applications, modern web frameworks (React, Vue, Angular, Svelte)

### Java

**What you get**:

- **Language Server**: Eclipse JDT.LS (the same engine as VS Code)
- **Testing**: JUnit and TestNG support with visual test runner
- **Debugging**: Full debugging with Java Debug Adapter
- **Build Tools**: Maven and Gradle integration
- **Code Generation**: Generate getters, setters, constructors, and more
- **Code Scaffolding**: Java class, record, enum, and interface templates
- **Refactoring**: Rename, extract method, extract variable, and more
- **Spring Boot**: Spring Boot integration with boot-specific tooling
- **Project Management**: Automatic classpath detection and management

**How it helps you**:

- Enterprise Java development with IDE-quality support
- Spring Boot development with all the tools you need
- Automatic import management
- Quick fixes for common problems
- Seamless Maven/Gradle builds

**Perfect for**: Enterprise applications, Spring Boot, Android development,
backend services

### .NET (C Sharp, F Sharp, VB.NET)

**What you get**:

- **Language Server**: Roslyn (Microsoft's official language server) via
  easy-dotnet
- **Testing**: VSTest integration with visual results
- **Debugging**: netcoredbg for full debugging support
- **Code Generation**: Create classes, interfaces, MediatR patterns (commands,
  requests, events, handlers)
- **Code Scaffolding**: C# class, interface, enum, record, and exception
  templates
- **Formatting**: CSharpier for consistent code style
- **Project Management**: Solution and project file support
- **NuGet**: Package management integration

**How it helps you**:

- ASP.NET Core development with full IntelliSense
- CQRS patterns with MediatR templates
- Entity Framework integration
- Quick navigation in large solutions
- Cross-platform .NET development

**Perfect for**: Web APIs, microservices, desktop applications, game development
with Unity

### Go

**What you get**:

- **Language Server**: gopls (official Go language server)
- **Testing**: go test integration with visual results
- **Debugging**: delve debugger integration
- **Code Generation**: struct tags, interface implementation, test files
- **Code Scaffolding**: Go struct, interface, and test file templates
- **Formatting**: gofmt/goimports automatic formatting
- **Build Tools**: go build, go mod support
- **Refactoring**: gorename, goimpl for safe refactoring

**How it helps you**:

- Fast, efficient Go development
- Automatic imports management
- Generate boilerplate code (tags, tests, etc.)
- Concurrent code debugging
- Microservices development

**Perfect for**: Microservices, command-line tools, cloud applications,
concurrent systems

### Rust

**What you get**:

- **Language Server**: rust-analyzer (best-in-class Rust tooling)
- **Testing**: cargo test integration
- **Debugging**: lldb/codelldb for debugging
- **Crate Management**: crates.nvim for dependency management
- **Build Tools**: Cargo integration with visual feedback
- **Compiler Errors**: Clear, actionable error messages
- **Bacon**: Continuous compilation in the background

**How it helps you**:

- Write safe, fast Rust code with excellent tooling
- Understand complex compiler errors
- Manage dependencies easily
- Test-driven development
- Systems programming with confidence

**Perfect for**: Systems programming, WebAssembly, CLI tools,
performance-critical applications

### C and C++

**What you get**:

- **Language Server**: clangd for C/C++ intelligence
- **Debugging**: lldb/codelldb integration
- **Testing**: CTest integration
- **Formatting**: clang-format for consistent style
- **Build Systems**: CMake, Make support
- **Header/Source**: Quick switching between headers and source files

**How it helps you**:

- Modern C++ development with C++20 support
- Navigate large C/C++ codebases
- Understand complex types and templates
- Debug memory issues
- Cross-platform development

**Perfect for**: Systems programming, game development, embedded systems,
performance-critical code

### Kotlin

**What you get**:

- **Language Server**: kotlin-language-server for code intelligence
- **Linting**: ktlint for code style enforcement
- **Debugging**: kotlin-debug-adapter for full debugging support
- **Build Tools**: Gradle and Maven integration

**Perfect for**: Android development, Spring Boot with Kotlin, multiplatform
projects

### Bash

**What you get**:

- **Language Server**: bash-language-server for script intelligence
- **Syntax highlighting**: Full Treesitter-based highlighting
- **ShellCheck integration**: Linting for common shell scripting issues

**Perfect for**: Shell scripting, automation, DevOps workflows

### PHP

**What you get**:

- **Language Servers**: Intelephense and Laravel Language Server
- **Formatting**: php-cs-fixer for consistent code style
- **Syntax highlighting**: Treesitter-based PHP parsing and highlighting

**Perfect for**: PHP applications, Laravel projects, backend web development

### Pascal

**What you get**:

- **Language Server**: pascal-language-server (custom Mason registry)
- **Syntax highlighting**: Treesitter-based highlighting

**Perfect for**: Legacy Pascal projects, Free Pascal development

### LaTeX

**What you get**:

- **Language Server**: texlab for completions, references, and diagnostics
- **Syntax highlighting**: Treesitter-based highlighting for LaTeX and BibTeX
- **Formatting**: latexindent for consistent document formatting
- **Compilation**: VimTeX integration with continuous compilation via `latexmk`
- **PDF Viewing**: Zathura PDF viewer with forward/inverse search
- **Error Reporting**: Quick access to compilation errors

**How it helps you**:

- Compile and preview documents without leaving the editor
- Navigate compilation errors quickly
- Format your LaTeX source consistently
- Get intelligent completions for commands, environments, and citations

**Perfect for**: Academic papers, theses, technical documentation, scientific
publishing

### SQL

**What you get**:

- **Language Server**: sqls for completions and database introspection
- **Diagnostics and Formatting**: sqlfluff with per-buffer dialect awareness
- **Dialect Selection**: 28 SQL dialects (PostgreSQL, MySQL, SQLite, T-SQL,
  BigQuery, Snowflake, DuckDB, Oracle, and more) configurable per buffer,
  dynamically adjusting diagnostics and formatting rules
- **Automatic Dialect Detection**: Changing the active database connection
  automatically sets the matching SQL dialect
- **Database Connections**: db-cli-adapter integration for managing and
  switching between multiple database connections
- **Query Execution**: Run the entire buffer or individual queries against the
  active connection
- **Recursive Query Selection**: When running a selection, Tree-sitter walks
  upward from the cursor to find all enclosing SQL statements (subqueries,
  statements, full program), letting you choose which level to execute
- **CSV Output**: Query results in CSV format with in-editor column-based
  viewing via csvview

**How it helps you**:

- Work with multiple databases and dialects without leaving the editor
- Get accurate linting and formatting tuned to each dialect
- Execute queries at any nesting level with a single action
- Browse query results as formatted tables inside Neovim

**Perfect for**: Database development, data analysis, query authoring across
multiple SQL engines

### Other Languages

**Lua**:

- Neovim plugin development
- Game development (Love2D, etc.)
- Embedded scripting

**Markdown**:

- Beautiful rendering in the editor
- Table of contents generation
- Mermaid diagrams
- Live preview

**Data Formats** (JSON, YAML, TOML, XML):

- Schema validation
- Formatting and linting
- Quick navigation in large files

**CMake**:

- Build system support
- Syntax highlighting and completion

**gRPC/Protocol Buffers**:

- .proto file support
- Code generation integration

**CSV/TSV**:

- Column-based viewing
- Easy navigation in data files
