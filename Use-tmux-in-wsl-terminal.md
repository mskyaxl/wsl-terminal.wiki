1. Install tmux in WSL.

2. Set `use_tmux=1` in `etc/wsl-terminal.conf`:

3. add these codes to `.bashrc/.zshrc`:

```
[[ -z "$TMUX" && -n "$USE_TMUX" ]] && {
    [[ -n "$ATTACH_ONLY" ]] && {
        tmux a 2>/dev/null || {
            cd && exec tmux
        }
        exit
    }

    tmux new-window -c "$PWD" 2>/dev/null && exec tmux a
    exec tmux
}
```