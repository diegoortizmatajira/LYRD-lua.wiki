# How LYRD Works: The Layer Architecture

[[Home]]


LYRD is built using a **layer system** - think of it like building blocks that
you can stack together. Each layer adds a specific feature or capability to your
editor.

**What makes this powerful?**

1. **Modular Design**: Each feature (like Python support, Git integration, or AI
   assistance) lives in its own layer. This means:
   - Features don't interfere with each other
   - You can disable features you don't need
   - Adding new features is straightforward

2. **Smart Loading**: LYRD only loads the features you're actually using. For
   example:
   - Python tools only load when you open a Python file
   - Database tools only load when you need them
   - This keeps Neovim fast and responsive

3. **Consistent Experience**: All features work the same way across different
   languages. For example:
   - `LYRDCodeRun` runs your code regardless of the language
   - `LYRDTest` runs tests whether you're writing Python, Java, or JavaScript
   - `LYRDDebug` starts debugging in any supported language

4. **Easy Customization**: Don't like a feature? You can:
   - Skip specific layers in a simple configuration file
   - Override settings without modifying the core files
   - Add your own layers for custom functionality
