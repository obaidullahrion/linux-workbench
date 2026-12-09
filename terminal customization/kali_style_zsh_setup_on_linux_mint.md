# Kali-Style Zsh Terminal Setup on Linux Mint

This guide configures **Zsh** with **Oh My Zsh** on Linux Mint using a green Kali-inspired two-line prompt (`┌──(user@host)-[~] / └─$`), tab autofill, command history autosuggestions, and live syntax highlighting.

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

Change your default shell from Bash to Zsh (enter your password when prompted):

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

Install Oh My Zsh unattended without overwriting your shell session yet:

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

## 5. Configure `~/.zshrc` (Green Kali Prompt + Plugins)

Write your `~/.zshrc` configuration with Oh My Zsh, the plugins, and the two-line green prompt ending with `$` (or `#` when logged in as `root`):

```bash
cat << 'EOF' > ~/.zshrc
export ZSH="$HOME/.oh-my-zsh"
ZSH_THEME=""

# Oh My Zsh handles keybindings and Tab completion automatically
plugins=(git zsh-autosuggestions zsh-syntax-highlighting)

source $ZSH/oh-my-zsh.sh

# Autosuggestion highlight color (press Right Arrow to accept)
ZSH_AUTOSUGGEST_HIGHLIGHT_STYLE="fg=#1EA4F0"

# Kali-style two-line prompt in green with $ symbol
PROMPT='%F{green}┌──(%B%n@%m%b%F{green})-[%B%F{white}%~%b%F{green}]%f
%F{green}└─%B%(!.#.$)%b%f '
EOF
```

---

## 6. Reload and Test

Reload Zsh in your current terminal window:

```bash
exec zsh
```

### Quick Checklist
- **Prompt:** Displays `┌──(user@host)-[~]` and `└─$ ` in green.
- **Navigation:** Left/Right arrows, `Home`/`End`, and `Ctrl + Left/Right` move smoothly.
- **Tab Autofill:** Typing `cd ` and pressing `Tab` opens an interactive selection menu.
- **Autosuggestions:** Typing a previous command shows a dimmed suggestion; press `→` (Right Arrow) to accept it.
- **Syntax Highlighting:** Valid commands turn green as you type; invalid commands turn red.

---

## Optional: Clean Uninstall / Reset

If you ever want to remove Oh My Zsh and revert back to Bash:

```bash
rm -rf ~/.oh-my-zsh ~/.zshrc ~/.zsh_history ~/.zcompdump*
chsh -s /bin/bash && exec bash
```