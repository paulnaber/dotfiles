Dotfiles Management (Bare Repo Approach)
Diese Dotfiles werden über ein Bare Git Repository verwaltet. Das bedeutet, die Dateien liegen direkt im `$HOME`, aber die Git-Historie ist separat in `~/.dotfiles`.

Setup auf einem neuen Rechner

1. Alias temporär definieren: `alias dot='/usr/bin/git --git-dir=$HOME/.dotfiles/ --work-tree=$HOME'`
2. Repo klonen: `git clone --bare https://github.com/paulnaber/dotfiles.git $HOME/.dotfiles`
3. Konfiguration setzen: `dot config --local status.showUntrackedFiles no`
4. Checkout (Achtung: evtl. vorhandene Dateien sichern): `dot checkout`

Tägliche Nutzung

• Status prüfen: `dot status`  
• Datei hinzufügen: `dot add .zshrc`  
• Speichern: `dot commit -m "Update"`  
• Hochladen: `dot push`

Secrets

• Private Keys oder Tokens niemals adden!

How to set it up when starting from scratch?

create .dotfiles directory in you home directory (a bare repo)
```
cd ~
git init --bare -b main "$HOME/.dotfiles"
```

set this alias in your configs (.zshrc for example)
```
alias dot='/usr/bin/git --git-dir="$HOME/.dotfiles" --work-tree="$HOME"'
```
