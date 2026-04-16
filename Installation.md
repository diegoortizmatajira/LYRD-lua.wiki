# Installation

[[Home]]


### Prerequisites

- **Neovim 0.11.0 or higher**: LYRD requires a recent version of Neovim (uses
  native LSP config via `vim.lsp.enable()`)
- **Git**: For cloning the repository and managing plugins
- **A Nerd Font**: For icons to display correctly (recommended: JetBrains Mono
  Nerd Font, FiraCode Nerd Font, or Hack Nerd Font)
- **ripgrep**: For fast text searching
- **fd**: For fast file finding (optional but recommended)
- **Node.js**: Required for many language servers
- **Python 3**: Required for Python development and some plugins

### Basic Installation

1. **Backup your existing Neovim configuration** (if you have one):

   ```bash
   mv ~/.config/nvim ~/.config/nvim.backup
   mv ~/.local/share/nvim ~/.local/share/nvim.backup
   mv ~/.local/state/nvim ~/.local/state/nvim.backup
   mv ~/.cache/nvim ~/.cache/nvim.backup
   ```

2. **Clone LYRD into your Neovim config folder**:

   ```bash
   git clone https://github.com/diegoortizmatajira/LYRD-lua.git ~/.config/nvim/lua/LYRD
   ```

3. **Create a symbolic link to the init script**:

   ```bash
   ln -s ~/.config/nvim/lua/LYRD/root-init.lua ~/.config/nvim/init.lua
   ```

4. **Launch Neovim**:

   ```bash
   nvim
   ```

5. **Wait for plugins to install**: On first launch, LYRD will automatically:
   - Install the Lazy.nvim plugin manager
   - Download and install all configured plugins
   - This may take a few minutes depending on your internet connection

6. **Restart Neovim**: After the initial installation completes, restart Neovim
   to ensure everything is loaded correctly.

### Post-Installation

**Install Language Tools**:

LYRD will prompt you to install language servers and tools as needed. You can
also manually install tools:

1. Open Neovim
2. Run the `LYRDToolManager` command to open Mason (the tool manager)
3. Browse and install the tools you need

**Common tools to install**:

- Python: `basedpyright`, `ruff`, `debugpy`
- JavaScript/TypeScript: `typescript-language-server`, `prettier`
- Java: `jdtls`, `java-debug-adapter`
- PHP: `intelephense`, `laravel-ls`, `php-cs-fixer`
- Go: `gopls`, `delve`
- Rust: `rust-analyzer`, `codelldb`
- C/C++: `clangd`, `clang-format`

**Verify Installation**:

Run the health check to see if everything is working:

```vim
:checkhealth LYRD
```

This will show you:

- Which features are working correctly
- Missing dependencies
- Recommended installations
