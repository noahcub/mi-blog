---
title: Instalación y configuración zsh en Fedora 45
description: Configuración de zsh en Fedora simulando el comportamiento de Oh-my-zsh
date: 2026-11-29 07:00:00+02:00
draft: false
categories:
   - Fedora
tags:
   - Admin
weight: 1
---

# Zsh ligero en Fedora (sin Oh My Zsh)

Configuración final: zsh + autosuggestions + syntax-highlighting + completions + prompt con Starship.

## 1. Instalar paquetes

```bash
sudo dnf install zsh zsh-autosuggestions zsh-syntax-highlighting
chsh -s $(which zsh)    # si falta chsh: sudo dnf install util-linux-user
```

Cierra sesión y vuelve a entrar para que cambie la shell por defecto.

> `zsh-completions` **no está** en los repos de Fedora, se instala desde GitHub (paso 2).
> Si dnf avisa de que una actualización offline pendiente quedó invalidada, ejecuta `sudo dnf upgrade --refresh`.

## 2. zsh-completions desde GitHub

```bash
git clone --depth 1 https://github.com/zsh-users/zsh-completions ~/.zsh/zsh-completions
```

Para actualizarlo: `git -C ~/.zsh/zsh-completions pull`

## 3. Starship (binario en el home)

Starship tampoco está en los repos oficiales de Fedora.

```bash
mkdir -p ~/.local/bin
curl -sS https://starship.rs/install.sh | sh -s -- -b ~/.local/bin
starship --version
```

## 4. Nerd Font (para los iconos del prompt)

Sin una Nerd Font, los iconos (logo de Fedora, rama de git...) salen como símbolos raros o cuadraditos.

```bash
mkdir -p ~/.local/share/fonts/JetBrainsMonoNF
cd /tmp
curl -LO https://github.com/ryanoasis/nerd-fonts/releases/latest/download/JetBrainsMono.zip
unzip -o JetBrainsMono.zip -d ~/.local/share/fonts/JetBrainsMonoNF
fc-cache -fv
```

Después, en las preferencias del terminal, elige la fuente **JetBrainsMono Nerd Font** y reinicia el terminal.

## 5. `~/.zshrc`

```zsh
export PATH="$HOME/.local/bin:$PATH"

# Historial
HISTFILE=~/.zsh_history
HISTSIZE=50000
SAVEHIST=50000
setopt SHARE_HISTORY HIST_IGNORE_ALL_DUPS HIST_IGNORE_SPACE
alias h='history'
alias hgrep='history | grep'

# Completado (el fpath SIEMPRE antes de compinit)
fpath=(~/.zsh/zsh-completions/src $fpath)
autoload -Uz compinit && compinit
zstyle ':completion:*' menu select
zstyle ':completion:*' matcher-list 'm:{a-z}={A-Z}'

# Plugin "sudo": pulsa ESC dos veces para anteponer/quitar sudo
sudo-command-line() {
  [[ -z $BUFFER ]] && BUFFER="$(fc -ln -1)"
  [[ $BUFFER == sudo\ * ]] && BUFFER="${BUFFER#sudo }" || BUFFER="sudo $BUFFER"
  CURSOR=${#BUFFER}
}
zle -N sudo-command-line
bindkey '\e\e' sudo-command-line

# Búsquedas en navegador (sustituye al plugin web-search)
ddg() { xdg-open "https://duckduckgo.com/?q=${(j:+:)@}" }       # Busqueda en DuckDuckGo
ghs()  { xdg-open "https://github.com/search?q=${(j:+:)@}" }    # Busqueda en GitHub
wiki() { xdg-open "https://es.wikipedia.org/w/index.php?search=${(j:+:)@}" }    # Busqueda en Wikipedia

# Alias de git
alias gst='git status'
alias gco='git checkout'
alias gcm='git commit -m'
alias gp='git push'
alias gl='git pull'
alias gd='git diff'
alias glog='git log --oneline --graph --decorate'

# Plugins (syntax-highlighting siempre el último de los plugins)
source /usr/share/zsh-autosuggestions/zsh-autosuggestions.zsh
source /usr/share/zsh-syntax-highlighting/zsh-syntax-highlighting.zsh

# Fin: va al final de la línea (y si ya estás al final, acepta la sugerencia)
bindkey '^[[F'  end-of-line
bindkey '^[OF'  end-of-line
bindkey '^[[4~' end-of-line

# Inicio
bindkey '^[[H'  beginning-of-line
bindkey '^[OH'  beginning-of-line
bindkey '^[[1~' beginning-of-line

# Supr
bindkey '^[[3~' delete-char

# Prompt (siempre al final)
eval "$(starship init zsh)"
```

Aplicar cambios: `exec zsh`

### Notas

- Si algún día se ve un aviso de "insecure directories", ejecuta `compaudit` y corrige permisos con `chmod go-w`.
- Para saber qué código envía una tecla: `cat -v`, pulsar la tecla y `Ctrl+C`.
- Teclas extra opcionales: `bindkey '^[[1;5C' forward-word` (Ctrl+→) y `bindkey '^[[1;5D' backward-word` (Ctrl+←).

## 6. `~/.config/starship.toml`

```toml
# Icono de Fedora + usuario@máquina + directorio + git
format = """
$os$username$hostname$directory$git_branch$git_status$all
$character"""

[os]
disabled = false
format = "[$symbol]($style) "
style = "bold blue"

[os.symbols]
Fedora = "\uf30a "

[username]
show_always = true
format = "[$user]($style)"
style_user = "bold green"
style_root = "bold red"

[hostname]
ssh_only = false
format = "[@$hostname]($style) "
style = "bold green"
```

### Variantes

- Quitar el icono de distro: `disabled = true` en `[os]`.
- Otro símbolo para Fedora: `Fedora = "● "` (funciona con cualquier fuente).
- Menos módulos al entrar en proyectos (Python, Node...): quitar `$all` del `format`.
- Prompt sin iconos: `starship preset plain-text-symbols -o ~/.config/starship.toml` (**sobrescribe** el archivo, haz copia antes).

## 7. Sobre el historial

- `history` en zsh solo muestra los últimos 16 comandos; `history 1` muestra todo.
- Con `HIST_IGNORE_ALL_DUPS` se borran los comandos repetidos, por eso faltan números en la lista.
- Con `HIST_IGNORE_SPACE` no se guardan los comandos que empiezan por espacio.
- Para conservar repetidos no consecutivos, cambiar a `setopt HIST_IGNORE_DUPS`.  
  
Comdando útiles con el historial:

```toml
history 1 # Ver el historial  completo

history -i 1      # con fecha y hora (formato ISO)
history -E 1      # con fecha y hora (formato europeo dd.mm.aaaa)
history -10       # solo los últimos 10
```

# Podemos modificar nuestro alias para ver el historial completo:
```toml
alias h='history 1'
alias hgrep='history 1 | grep'

# Cargamos la nueva configuración
exec zsh
```

## 8. ¿Y Oh My Zsh?

No hace falta para esta configuración. Si se quiere comparar el arranque: `time zsh -i -c exit`.