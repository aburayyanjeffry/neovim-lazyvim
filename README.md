# Neovim + LazyVim Setup with File Tree and Terminal

A VSCode-like Neovim setup using:

- **LazyVim** - Neovim configuration framework
- **Neo-tree.nvim** - File explorer sidebar
- **ToggleTerm.nvim** - Integrated terminal at the bottom

The goal is to have:

```
+--------------------------------+
|            Editor              |
|                                |
|                                |
|                                |
+--------------------------------+
|            Terminal            |
+--------------------------------+
```

With:

- File tree on the left
- Code editor in the middle
- Terminal at the bottom

---

# 1. Install Neovim

## macOS

Using Homebrew:

```bash
brew install neovim
```

Check version:

```bash
nvim --version
```

Recommended:

```
NVIM v0.10+
```

---

# 2. Install LazyVim

Backup existing Neovim config:

```bash
mv ~/.config/nvim ~/.config/nvim.backup
```

Clone LazyVim starter:

```bash
git clone https://github.com/LazyVim/starter ~/.config/nvim
```

Remove starter git history:

```bash
rm -rf ~/.config/nvim/.git
```

Start Neovim:

```bash
nvim
```

LazyVim will automatically install plugins.

---

# 3. Install Required Tools

## Git

```bash
brew install git
```

## Ripgrep

Used for searching files:

```bash
brew install ripgrep
```

## fd

Used by Telescope:

```bash
brew install fd
```

## Node.js

Required by some LSP tools:

```bash
brew install node
```

---

# 4. Configure Neo-tree File Explorer

Create:

```bash
mkdir -p ~/.config/nvim/lua/plugins
```

Create:

```
~/.config/nvim/lua/plugins/neo-tree.lua
```

Add:

```lua
return {
  "nvim-neo-tree/neo-tree.nvim",
  opts = {
    window = {
      position = "left",
      width = 32,
    },
    filesystem = {
      follow_current_file = {
        enabled = true,
      },
      hijack_netrw_behavior = "open_current",
    },
  },
}
```

Restart Neovim:

```bash
nvim
```

---

# 5. Configure ToggleTerm Terminal

Create:

```
~/.config/nvim/lua/plugins/toggleterm.lua
```

Add:

```lua
return {
  "akinsho/toggleterm.nvim",
  version = "*",
  opts = {
    size = 15,
    open_mapping = [[<C-\>]],
    direction = "horizontal",
    shade_terminals = false,
    start_in_insert = true,
    persist_size = true,
    close_on_exit = true,
  },
}
```

Restart Neovim.

---

# 6. Useful Keyboard Shortcuts

## File Tree

Open Neo-tree:

```
<leader>e
```

Example:

```
Space + e
```

Navigate:

```
j       down
k       up
Enter   open file
q       close tree
```

---

## Terminal

Open terminal:

```
Ctrl + \
```

Close terminal:

```
Ctrl + \
```

Terminal mode:

Exit terminal insert mode:

```
Ctrl + x
```

or:

```
Ctrl + \
Ctrl + n
```

---

# 7. VSCode-like Workflow

Recommended layout:

```
Neo-tree          Editor

+---------+----------------+
|         |                |
| Files   |  main.lua      |
|         |                |
|         |                |
+---------+----------------+
|                           |
| Terminal                  |
+---------------------------+
```

Workflow:

1. Open project:

```bash
nvim .
```

2. Open file tree:

```
Space e
```

3. Edit files

4. Open terminal:

```
Ctrl + \
```

5. Run commands:

```bash
git status
kubectl get pods
terraform plan
```

---

# 8. Troubleshooting Lua Errors

If you see:

```
E5107: unexpected symbol near ':'
```

Check syntax:

```bash
find ~/.config/nvim/lua -name "*.lua" -exec luac -p {} \;
```

Common mistake:

Wrong:

```lua
opts: {
}
```

Correct:

```lua
opts = {
}
```

---

# 9. Update Plugins

Inside Neovim:

```vim
:Lazy update
```

Check plugin status:

```vim
:Lazy
```

---

# 10. Final Result

You now have a Neovim environment similar to VSCode:

✅ LazyVim plugin management  
✅ File explorer sidebar  
✅ Integrated terminal  
✅ Telescope search  
✅ LSP support  
✅ Git integration  
✅ Kubernetes-friendly workflow  

Example daily workflow:

```bash
nvim .
```

```
Space + e     -> Browse files
Ctrl + \      -> Terminal
Space + ff    -> Find files
Space + fg    -> Search text
```

Enjoy your terminal-based IDE 🚀
