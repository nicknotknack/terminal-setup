# terminal-setup

Мой терминал на macOS: **Ghostty + Starship + zsh**. Разбор в [видео](https://youtu.be/J890BKXSMZU).

## Установка через Claude Code

Вставь в Claude Code:

```
Set up my terminal from https://github.com/nicknotknack/terminal-setup for me: follow its README step by step
```

## Вручную

Выполняй блоки по порядку. Повторный запуск безопасен: дублей не будет, а твои прежние конфиги один раз сохраняются рядом с расширением `.bak`.
Нужен Homebrew: https://brew.sh

### 1. Программы

```bash
brew install --cask ghostty
brew install starship zsh-autosuggestions zsh-syntax-highlighting
```

### 2. Конфиг Ghostty

```bash
d="$HOME/Library/Application Support/com.mitchellh.ghostty"
mkdir -p "$d"
[ -f "$d/config.ghostty" ] && [ ! -f "$d/config.ghostty.bak" ] && cp "$d/config.ghostty" "$d/config.ghostty.bak"
curl -fsSL https://raw.githubusercontent.com/nicknotknack/terminal-setup/main/config.ghostty -o "$d/config.ghostty"
```

### 3. Конфиг Starship

Цвета меняются в строке `palette`: `catppuccin_mocha`, `tokyo_night`, `gruvbox`, `nord`. Иконки в Ghostty работают из коробки, в других терминалах нужен Nerd Font.

```bash
mkdir -p ~/.config
[ -f ~/.config/starship.toml ] && [ ! -f ~/.config/starship.toml.bak ] && cp ~/.config/starship.toml ~/.config/starship.toml.bak
curl -fsSL https://raw.githubusercontent.com/nicknotknack/terminal-setup/main/starship.toml -o ~/.config/starship.toml
```

### 4. zsh

Без «Last login» при открытии, Starship, Ctrl+Z на пустой строке возвращает программу из фона, подсказки и подсветка команд (подсветка подключается последней).

```bash
touch ~/.hushlogin

grep -q 'starship init zsh' ~/.zshrc 2>/dev/null || echo 'eval "$(starship init zsh)"' >> ~/.zshrc

grep -q 'ctrl-z-fg' ~/.zshrc 2>/dev/null || cat >> ~/.zshrc <<'EOF'

# Ctrl+Z на пустом промпте — вернуть программу из фона (fg)
ctrl-z-fg() { [[ -z $BUFFER ]] && { BUFFER=fg; zle accept-line } }
zle -N ctrl-z-fg
bindkey '^Z' ctrl-z-fg
EOF

grep -q 'zsh-autosuggestions.zsh' ~/.zshrc 2>/dev/null || cat >> ~/.zshrc <<'EOF'
source $HOMEBREW_PREFIX/share/zsh-autosuggestions/zsh-autosuggestions.zsh
source $HOMEBREW_PREFIX/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh
EOF
```

### 5. Готово

Открой Ghostty: настройки применятся в новом окне.
