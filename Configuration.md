# Configuration

[[Home]]


### Local Configuration File

LYRD allows you to customize settings without modifying the core files. Your
personal configuration is stored in:

```bash
~/.local/share/nvim/lyrd/lyrd-local.lua
```

To edit your local configuration:

1. Run the `LYRDEditLocalConfig` command in Neovim
2. Or manually create/edit the file

### Skipping Layers

If you don't need certain features, you can skip loading specific layers. In
your local config file:

```lua
return {
    skip_layers = {
        "LYRD.layers.ai-dev",      -- Skip AI features
        "LYRD.layers.docker",      -- Skip Docker integration
        "LYRD.layers.kubernetes",  -- Skip Kubernetes features
    }
}
```

**Common layers you might want to skip**:

- `LYRD.layers.ai-dev` - AI-powered coding assistance
- `LYRD.layers.docker` - Docker integration
- `LYRD.layers.kubernetes` - Kubernetes tools
- `LYRD.layers.repl` - Interactive REPL/Jupyter support
- `LYRD.layers.grammar` - Grammar checking
- `LYRD.layers.static-website` - Hugo integration
- `LYRD.layers.lang.java` - Java support
- `LYRD.layers.lang.dotnet` - .NET support
- `LYRD.layers.lang.rust` - Rust support

Skipping unused layers reduces startup time and memory usage.

### Customizing Keybindings

While LYRD's default keybindings are well thought out, you can override them in
your local config or add your own mappings directly in Neovim:

```lua
-- In your local config or in Neovim
vim.keymap.set('n', '<your-key>', '<your-command>', { desc = 'Your description' })
```

### AI Provider Configuration

LYRD supports multiple AI providers. By default, it's configured for GitHub
Copilot, but you can switch providers or disable AI features entirely.

To configure AI settings, you can modify the AI layer settings in your local
configuration or check the `ai-dev.lua` layer for provider options (Copilot,
Codeium, TabNine).

### Theme Customization

LYRD comes with multiple themes. Use the `LYRDApplyNextTheme` command to cycle
through themes, and `LYRDApplyCurrentTheme` to apply the current theme
permanently.

### Project-Specific Settings

For project-specific configurations, you can create a `.nvim.lua` file in your
project root with custom settings. This is useful for:

- Project-specific tasks
- Custom commands
- Environment variables
- Build configurations

### Updating LYRD

To update LYRD to the latest version:

```bash
cd ~/.config/nvim/lua/LYRD
git pull
```

Then in Neovim, update plugins:

1. Run the `LYRDPluginsUpdate` command to update all plugins
2. Restart Neovim

### Troubleshooting

**Plugins not loading?**

- Run `:Lazy sync` to reinstall plugins
- Check `:checkhealth lazy`

**Language features not working?**

- Install the language server via Mason using the `LYRDToolManager` command
- Check `:LspInfo` to see if the server is running
- Run `:checkhealth lsp`

**Performance issues?**

- Skip unused layers (see Configuration above)
- Disable AI features if not needed
- Check for large files (LYRD disables some features for files >5MB)

**Icons not showing?**

- Install a Nerd Font and configure your terminal to use it
- Check `:checkhealth` for icon-related issues

### Getting Help

- **In-editor help**: Run `LYRDSearchKeyMappings` to see buffer-specific keymaps
- **Command palette**: Run `LYRDSearchCommands` to search all available commands
- **Mason tools**: Run `LYRDToolManager` to manage language servers and tools
- **Health check**: Run `:checkhealth LYRD` to diagnose issues

### Learning Resources

**Start small**: Focus on learning a few commands at a time:

1. **Week 1**: File navigation and search
2. **Week 2**: Code navigation (go to definition, find references, hover docs)
3. **Week 3**: Running and testing
4. **Week 4**: Git integration
5. **Week 5**: Debugging

**Explore gradually**: Press a leader key and pause to see what commands are
available. The which-key popup will show you all options with descriptions. See
the [Keyboard-Driven Workflow](#keyboard-driven-workflow) section for detailed
shortcut mappings.

**Customize to your needs**: Don't be afraid to skip features you don't use and
add your own customizations.

---
