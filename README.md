# Terminal Configuration Setup Guide

This guide documents my personal terminal configuration setup for macOS, including Oh-My-Zsh, NVM, pyenv, and other development tools.

## 🚀 Quick Setup for New Machine

### 1. Install Homebrew (Apple Silicon)

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

After installation, add to PATH:

```bash
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zshrc
export PATH="/opt/homebrew/bin:$PATH"
```

### 2. Install Oh-My-Zsh

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

### 3. Install NVM (Node Version Manager)

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
```

### 4. Install pyenv

```bash
brew install pyenv
```

### 5. Install VS Code CLI

```bash
brew install --cask visual-studio-code
```

## 📁 Configuration Files

### Main Configuration: `~/.zshrc`

This is your primary zsh configuration file with the following key components:

```bash
# Oh-My-Zsh configuration
export ZSH="$HOME/.oh-my-zsh"
ZSH_THEME="robbyrussell"
plugins=(git)

# NVM configuration
export NVM_DIR="$HOME/.nvm"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh"
[ -s "$NVM_DIR/bash_completion" ] && \. "$NVM_DIR/bash_completion"

# Homebrew (Apple Silicon)
eval "$(/opt/homebrew/bin/brew shellenv)"
export PATH="/opt/homebrew/bin:$PATH"

# VS Code CLI
export PATH="$PATH:/Applications/Visual Studio Code.app/Contents/Resources/app/bin"

# pyenv configuration
export PYENV_ROOT="$HOME/.pyenv"
[[ -d $PYENV_ROOT/bin ]] && export PATH="$PYENV_ROOT/bin:$PATH"
eval "$(pyenv init -)"
```

### Profile Configuration: `~/.zprofile`

```bash
# Add Visual Studio Code (code)
export PATH="$PATH:/Applications/Visual Studio Code.app/Contents/Resources/app/bin"
```

### Legacy Bash Profile: `~/.bash_profile`

This file is mostly commented out since switching to zsh, but contains historical configurations for reference.

## 🎨 Oh-My-Zsh Features

### Theme

- **Current Theme**: `robbyrussell`
- **Alternative Themes**: Available in `~/.oh-my-zsh/themes/`
- **Random Theme**: Set `ZSH_THEME="random"` for variety

### Plugins

- **Git Plugin**: Provides extensive git aliases and functions
- **Custom Plugins**: Can be added to `$ZSH_CUSTOM/plugins/`

### Useful Oh-My-Zsh Commands

```bash
# Update Oh-My-Zsh
omz update

# List available themes
ls ~/.oh-my-zsh/themes/

# List available plugins
ls ~/.oh-my-zsh/plugins/
```

## 🔧 Development Tools

### NVM (Node Version Manager)

```bash
# Install latest LTS Node.js
nvm install --lts

# Use specific version
nvm use 18.17.0

# Set default version
nvm alias default 18.17.0

# List installed versions
nvm ls
```

### pyenv (Python Version Manager)

```bash
# Install Python version
pyenv install 3.11.0

# Set global version
pyenv global 3.11.0

# Set local version for project
pyenv local 3.11.0

# List installed versions
pyenv versions
```

### Homebrew

```bash
# Update package list
brew update

# Upgrade packages
brew upgrade

# Search packages
brew search <package-name>

# Install package
brew install <package-name>
```

## 🚀 Useful Aliases

### Git Aliases (Oh-My-Zsh)

```bash
g=git                    # Quick git access
ga='git add'            # Add files
gst='git status'        # Check status
gco='git checkout'      # Checkout branch
gcb='git checkout -b'   # Create and checkout branch
gp='git push'           # Push changes
gl='git pull'           # Pull changes
glog='git log --oneline --decorate --graph'  # Pretty log
```

### Custom Aliases

```bash
l='ls -lah'             # Detailed list
la='ls -lAh'            # List all files
ll='ls -lh'             # List with human readable sizes
md='mkdir -p'           # Create directory with parents
rd=rmdir                # Remove directory
```

### Navigation Shortcuts

```bash
-='cd -'                # Go to previous directory
..='cd ..'              # Go up one level
...='cd ../..'          # Go up two levels
....='cd ../../..'      # Go up three levels
```

## 🛠️ Customization Tips

### Adding New Aliases

Add to `~/.zshrc`:

```bash
# Custom aliases
alias myalias='mycommand'
alias ll='ls -la'
```

### Adding New Functions

Add to `~/.zshrc`:

```bash
# Custom functions
myfunction() {
    echo "This is my custom function"
}
```

### Installing Additional Oh-My-Zsh Plugins

```bash
# Clone plugin to custom directory
git clone https://github.com/zsh-users/zsh-autosuggestions ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions

# Add to plugins array in .zshrc
plugins=(git zsh-autosuggestions)
```

### Custom Theme

Create custom theme in `$ZSH_CUSTOM/themes/`:

```bash
# Create custom theme file
touch $ZSH_CUSTOM/themes/mytheme.zsh-theme

# Set theme in .zshrc
ZSH_THEME="mytheme"
```

## 🔍 Troubleshooting

### Common Issues

#### Oh-My-Zsh not loading

```bash
# Check if .zshrc is sourced
source ~/.zshrc

# Verify Oh-My-Zsh installation
ls ~/.oh-my-zsh
```

#### NVM not working

```bash
# Reload shell configuration
source ~/.zshrc

# Check NVM installation
ls ~/.nvm
```

#### PATH issues

```bash
# Check current PATH
echo $PATH

# Reload shell configuration
source ~/.zshrc
```

### Reset Configuration

```bash
# Backup current configuration
cp ~/.zshrc ~/.zshrc.backup

# Reset to default Oh-My-Zsh configuration
cp ~/.oh-my-zsh/templates/zshrc.zsh-template ~/.zshrc
```

## 📚 Additional Resources

- [Oh-My-Zsh Documentation](https://ohmyz.sh/)
- [NVM Documentation](https://github.com/nvm-sh/nvm)
- [pyenv Documentation](https://github.com/pyenv/pyenv)
- [Homebrew Documentation](https://docs.brew.sh/)
- [Zsh Documentation](https://zsh.sourceforge.io/Doc/)

## 🔄 Maintenance

### Regular Updates

```bash
# Update Oh-My-Zsh
omz update

# Update Homebrew packages
brew update && brew upgrade

# Update NVM
nvm install-latest-npm

# Update pyenv
brew upgrade pyenv
```

### Backup Configuration

```bash
# Create backup directory
mkdir ~/terminal-config-backup

# Backup configuration files
cp ~/.zshrc ~/terminal-config-backup/
cp ~/.zprofile ~/terminal-config-backup/
cp ~/.bash_profile ~/terminal-config-backup/
```

---

**Last Updated**: $(date)
**Configuration Version**: 1.0
**Tested On**: macOS (Apple Silicon)
