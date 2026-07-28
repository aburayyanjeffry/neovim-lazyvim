# Neovim + LazyVim Setup with File Tree, Terminal and Telescope Search

A VSCode-like Neovim development environment using:

- **LazyVim** - Neovim configuration framework
- **Neo-tree.nvim** - File explorer sidebar
- **ToggleTerm.nvim** - Integrated terminal
- **Telescope.nvim** - Fuzzy finder and project search

The goal is to have:

```
+--------------------------------+
| Neo-tree |       Editor        |
|          |                     |
| Files    |   Kubernetes YAML   |
|          |                     |
+--------------------------------+
|          Terminal              |
+--------------------------------+
```

---

# 1. Install Neovim

## macOS

```bash
brew install neovim
```

Check:

```bash
nvim --version
```

Recommended:

```
NVIM v0.10+
```

---

# 2. Install LazyVim

Backup existing configuration:

```bash
mv ~/.config/nvim ~/.config/nvim.backup
```

Install LazyVim starter:

```bash
git clone https://github.com/LazyVim/starter ~/.config/nvim
```

Remove git history:

```bash
rm -rf ~/.config/nvim/.git
```

Start:

```bash
nvim
```

LazyVim will install plugins automatically.

---

# 3. Install Required Tools

## Git

```bash
brew install git
```

## Ripgrep

Required by Telescope live search:

```bash
brew install ripgrep
```

Verify:

```bash
rg --version
```

## fd

Required for fast file finding:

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

Restart Neovim.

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

# 6. Configure Telescope Search

Telescope is the fuzzy finder for Neovim.

It provides:

- Find files
- Search text in project
- Search buffers
- Search commands

It is similar to:

| VSCode | LazyVim |
|---|---|
| Cmd + P | Telescope Find Files |
| Cmd + Shift + F | Telescope Live Grep |
| Command Palette | Telescope Commands |

---

## Install Telescope

Create:

```
~/.config/nvim/lua/plugins/telescope.lua
```

Add:

```lua
return {
  "nvim-telescope/telescope.nvim",
  dependencies = {
    "nvim-lua/plenary.nvim",
    "nvim-telescope/telescope-fzf-native.nvim",
  },
  build = "make",
}
```

Restart Neovim:

```bash
nvim
```

Install plugins:

```vim
:Lazy sync
```

---

# 7. Telescope Usage

## Find Files

Shortcut:

```
Space + f + f
```

or:

```
:Telescope find_files
```

Example:

Search:

```
deployment
```

Results:

```
k8s/deployment.yaml
terraform/deployment.tf
scripts/deploy.sh
```

---

## Search Text in Project

Shortcut:

```
Space + f + g
```

or:

```
:Telescope live_grep
```

Example:

Search:

```
ClusterIP
```

Results:

```
k8s/service.yaml

type: ClusterIP
```

Useful Kubernetes searches:

```
ClusterIP
image:
replicas:
apiVersion:
kind: Service
```

---

## Search Open Buffers

Command:

```
:Telescope buffers
```

Quickly switch between opened files.

---

# 8. Keyboard Shortcuts

## File Explorer

Open Neo-tree:

```
Space + e
```

Navigation:

```
j       Down
k       Up
Enter   Open file
q       Close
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

Exit terminal mode:

```
Ctrl + x
Ctrl + n
```

---

## Search

```
Space ff     Find files
Space fg     Search text
```

---

# 9. Kubernetes DevOps Workflow

Example:

Open project:

```bash
nvim .
```

Search Kubernetes service:

```
Space fg
```

Type:

```
ClusterIP
```

Open result:

```
Enter
```

Edit YAML.

Open terminal:

```
Ctrl + \
```

Run:

```bash
kubectl apply -f service.yaml
kubectl get svc
kubectl describe svc my-service
```

---

# 10. Troubleshooting Lua Errors

If you see:

```
E5107: unexpected symbol near ':'
```

Validate Lua:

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

# 11. Update Plugins

Inside Neovim:

```vim
:Lazy update
```

Check plugins:

```vim
:Lazy
```

---

# Final Setup

You now have a terminal-based IDE:

✅ LazyVim  
✅ Neo-tree file explorer  
✅ ToggleTerm terminal  
✅ Telescope fuzzy search  
✅ LSP support  
✅ Git integration  
✅ Kubernetes-friendly workflow  

Daily workflow:

```
nvim .

Space e       → Browse files
Space ff      → Find file
Space fg      → Search text
Ctrl + \      → Terminal
```

Happy hacking with Neovim 🚀
