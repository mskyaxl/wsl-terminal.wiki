### 1. Can I use wsl-terminal with cmd.exe/powershell.exe/Cygwin/MSYS2?

No, wsl-terminal only supports Windows Subsystem for Linux (WSL).

### 2. Is `Options..` -> `Locale` `Character set` not work?

Yes, wsl-terminal does not pass $LANG to wslbridge, because mintty(or Cygwin) convert zh_CN/ja_JP/.../.UTF-8 to zh_CN/ja_JP/.../.UTF-8@cjknarrow. You can export LANG in .bashrc/.zshrc.