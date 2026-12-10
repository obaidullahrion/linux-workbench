# Kali-Style Zsh Terminal Setup on Linux Mint

This guide sets up **Zsh** with **Oh My Zsh** on Linux Mint featuring a high-contrast `#1EA4F0` electric-blue and slate Kali-style two-line prompt, smart history search, tab autofill menus, inline command autosuggestions, live syntax highlighting, and practical dev/sysadmin helper functions.

---

## 1. Install Required Packages

Update your package list and install `zsh`, `git`, and `curl`:

```bash
sudo apt update && sudo apt install -y zsh git curl
```

**Verify:**

```bash
zsh --version
```

---

## 2. Set Zsh as Your Default Login Shell

Switch your default login shell from Bash to Zsh (enter your user password when prompted):

```bash
chsh -s "$(command -v zsh)"
```

**Verify:**

```bash
grep "^$USER:" /etc/passwd
```

*(Confirm the end of the line displays `/usr/bin/zsh`. Log out and log back in later so desktop sessions pick it up globally.)*

---

## 3. Install Oh My Zsh

Install Oh My Zsh unattended without immediately switching or overwriting your session:

```bash
RUNZSH=no CHSH=no sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

**Verify:**

```bash
ls -d ~/.oh-my-zsh
```

---

## 4. Install Autosuggestions and Syntax Highlighting Plugins

Clone both plugins into Oh My Zsh's custom plugins directory:

```bash
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions
git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting
```

**Verify:**

```bash
ls ~/.oh-my-zsh/custom/plugins
```

---

## 5. Configure `~/.zshrc`

Write the full configuration to `~/.zshrc`:

```bash
cat << 'EOF' > ~/.zshrc
# ==============================================================================
# 1. CORE ENVIRONMENT & TERMINAL COMPATIBILITY
# ==============================================================================
export LANG=en_US.UTF-8
export LC_ALL=en_US.UTF-8
export TERM=xterm-256color
export EDITOR='nano'

# ==============================================================================
# 2. OH MY ZSH SETUP & PLUGINS
# ==============================================================================
export ZSH="$HOME/.oh-my-zsh"
ZSH_THEME=""

# Keep zsh-syntax-highlighting last in the list
plugins=(
  git
  sudo
  extract
  zsh-autosuggestions
  zsh-syntax-highlighting
)

source "$ZSH/oh-my-zsh.sh"

# ==============================================================================
# 3. HISTORY & SMART AUTOCOMPLETION
# ==============================================================================
HISTFILE=~/.zsh_history
HISTSIZE=50000
SAVEHIST=50000
setopt EXTENDED_HISTORY          # Save timestamps with commands
setopt HIST_EXPIRE_DUPS_FIRST    # Drop duplicates first when trimming
setopt HIST_IGNORE_DUPS          # Don't record consecutive duplicates
setopt HIST_IGNORE_SPACE         # Prefix command with a space to keep it out of history
setopt SHARE_HISTORY             # Share history across open terminal tabs

# Case-insensitive & partial-word Tab completion menu
zstyle ':completion:*' menu select
zstyle ':completion:*' matcher-list 'm:{a-zA-Z}={A-Za-z}' 'r:|[._-]=* r:|=*'
zstyle ':completion:*' list-colors "${(s.:.)LS_COLORS}"

# Up/Down arrows search history matching what you already typed
autoload -Uz up-line-or-beginning-search down-line-or-beginning-search
zle -N up-line-or-beginning-search
zle -N down-line-or-beginning-search
bindkey '^[[A' up-line-or-beginning-search
bindkey '^[[B' down-line-or-beginning-search
bindkey '^[OA' up-line-or-beginning-search
bindkey '^[OB' down-line-or-beginning-search

# Autosuggestion styling & keybinds (Right Arrow = full, Ctrl+Right = 1 word)
ZSH_AUTOSUGGEST_STRATEGY=(history completion)
ZSH_AUTOSUGGEST_HIGHLIGHT_STYLE="fg=#64748B"
bindkey '^[[1;5C' forward-word
bindkey '^[[1;5D' backward-word
bindkey '^H' backward-kill-word

# ==============================================================================
# 4. KALI-STYLE TWO-LINE PROMPT (HIGH-CONTRAST #1EA4F0 + SLATE + WHITE)
# ==============================================================================
setopt PROMPT_SUBST
autoload -Uz vcs_info
precmd() { vcs_info }
zstyle ':vcs_info:git:*' formats ' %F{#64748B}git:(%F{#1EA4F0}%b%F{#64748B})%f'
zstyle ':vcs_info:*' enable git

# Top line: slate frame + #1EA4F0 user@host + white path + git branch
# Bottom line: slate corner + #1EA4F0 $
PROMPT=$'\n''%F{#64748B}┌──(%B%F{#1EA4F0}%n@%m%b%F{#64748B})-[%B%F{#F8FAFC}%~%b%F{#64748B}]${vcs_info_msg_0_}%f
%F{#64748B}└─%B%F{#1EA4F0}%(!.#.$)%b%f '

# Right-side subtle timestamp
RPROMPT='%F{#475569}%D{%H:%M}%f'

# ==============================================================================
# 5. ALIASES, TIMING & HELPER FUNCTIONS
# ==============================================================================
REPORTTIME=3                     # Show timing stats for commands taking >3s

alias ll='ls -lahF --color=auto'
alias la='ls -A --color=auto'
alias grep='grep --color=auto'
alias cls='clear'
alias zshrc='${EDITOR:-nano} ~/.zshrc'
alias reload='exec zsh'
alias ports='ss -tulanp'
alias myip='curl -s https://ifconfig.me && echo'
alias dps='docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"'
alias dfh='df -hT -x tmpfs -x devtmpfs'
alias mem='free -h'

# Create a directory and jump straight into it
mkcd() {
  mkdir -p "$1" && cd "$1"
}

# Create a timestamped backup of a file: bak filename.conf
bak() {
  if [[ -z "$1" ]]; then
    echo "Usage: bak <file>"
    return 1
  fi
  cp -a "$1" "${1}.$(date +%Y%m%d_%H%M%S).bak"
}

# Show listeners/processes on a specific port: who-port 3000
who-port() {
  if [[ -z "$1" ]]; then
    echo "Usage: who-port <port>"
    return 1
  fi
  ss -tulpn "sport = :$1" 2>/dev/null || ss -tulpn | grep ":$1 "
}

# Quick network IP overview
netinfo() {
  echo "Local IPs:"
  ip -4 -br addr show | awk '{print "  " $1 ": " $3}'
  echo -n "Public IP: "
  curl -fsS --max-time 4 https://ifconfig.me || echo "unavailable"
  echo ""
}
EOF
```

---

## 6. Reload and Match Terminal Colors

Reload Zsh in your current terminal window:

```bash
exec zsh
```

### Optional: Match Your Terminal Window Background
To make `#1EA4F0` electric blue and `#F8FAFC` white pop cleanly:
1. Open **Edit → Preferences → Colors** in your terminal emulator.
2. Set **Background color** to `#0B0F17` (deep midnight) or `#09090B` (true dark) and **Text color** to `#F8FAFC`.

---

## 7. Quick Reference: Keybindings, Aliases & Helpers

| Feature / Command | What It Does |
| :--- | :--- |
| `Tab` | Opens an interactive, case-insensitive completion menu |
| `→` (Right Arrow) | Accepts the full inline history/completion autosuggestion |
| `Ctrl + →` | Accepts one word of the inline autosuggestion |
| `↑` / `↓` (Up/Down) | Searches history filtered by what you have already typed |
| `Ctrl + Backspace` | Deletes the entire previous word |
| `Esc` `Esc` | Prepends `sudo` to your current or previous command |
| `extract <archive>` | Extracts almost any archive (`.zip`, `.tar.gz`, `.tar.xz`, `.rar`, `.7z`) |
| `zshrc` / `reload` | Opens `~/.zshrc` in `nano` / reloads Zsh immediately (`exec zsh`) |
| `mkcd <dir>` | Creates a directory (including parent folders) and `cd`s into it |
| `bak <file>` | Saves a timestamped `.bak` copy of `<file>` before you edit it |
| `who-port <port>` | Shows which process is listening on `<port>` |
| `ports` | Lists all active listening TCP/UDP ports and processes |
| `netinfo` / `myip` | Displays local interface IPs + public IP, or just your public IP |
| `dps` / `dfh` / `mem` | Clean Docker container table, disk usage (excluding `tmpfs`), and RAM summary |

---

## 8. Clean Uninstall / Reset

If you ever want to remove Oh My Zsh and revert back to Bash:

```bash
rm -rf ~/.oh-my-zsh ~/.zshrc ~/.zsh_history ~/.zcompdump*
chsh -s /bin/bash && exec bash
```