### 1. Can I use wsl-terminal with cmd.exe/powershell.exe/Cygwin/MSYS2?

No, wsl-terminal only supports Windows Subsystem for Linux (WSL). But if you only want to run a command with cmd.exe or powershell.exe in WSL, [cbwin](https://github.com/goreliu/wsl-terminal#run-windows-programs-in-wsl) may help you.

### 2. Is `Options..` -> `Locale` `Character set` not work?

No, wsl-terminal does not pass $LANG to WSL, because mintty(or Cygwin) convert zh_CN/ja_JP/.../.UTF-8 to zh_CN/ja_JP/.../.UTF-8@cjknarrow. You can export LANG in .bashrc/.zshrc.