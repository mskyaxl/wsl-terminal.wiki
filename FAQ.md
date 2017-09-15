### 1. Can I use wsl-terminal with cmd.exe/powershell.exe?

No, wsl-terminal only supports Windows Subsystem for Linux (WSL). But if you only want to run a command with cmd.exe or powershell.exe in WSL, [cbwin](https://github.com/goreliu/wsl-terminal#run-windows-programs-in-wsl) may help you.

### 2. Is `Options..` -> `Locale` `Character set` not work?

No, wsl-terminal does not pass $LANG to WSL, because mintty(or Cygwin) convert zh_CN/ja_JP/.../.UTF-8 to zh_CN/ja_JP/.../.UTF-8@cjknarrow. You can export LANG in .bashrc/.zshrc.

### 3. What's the differents between wsl-terminal and [wsltty](https://github.com/mintty/wsltty)?

Well, both of them are based on cygwin/mintty/wslbridge, wsltty is a project of [mintty](https://github.com/mintty), but wsl-terminal is not.

wsl-terminal uses a unix-style directory structure (bin,etc,doc,usr), and doesn't provide an installer. wsltty has an installer.

wsl-terminal contains run-wsl-file.exe(can run any .sh/.py/.pl/.php/... script files in wsl-terminal) and vim.exe(can open any text files in vim, support Open With context menu in explorer.exe. vim.exe can be renamed to emacs.exe/nvim.exe/nano.exe/less.exe/... to open files in emacs/nvim/nano/less/...).

wsl-terminal will use tmux if use_tmux=1 set in etc/wsl-terminal.conf.
