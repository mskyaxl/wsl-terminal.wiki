### 1. Write to the clipboard in WSL.

```
alias clip="wrun clip"

#####

$ echo text | clip

$ cat text.txt | clip

$ clip
input text
^D
```

Read clipboard: download [paste.exe](http://www.c3scripts.com/tutorials/msdos/paste.html#exe) and:
```
clip() {
    [ "$1" = "-o" ] && {
        /init c:/path/to/paste.exe
        return
    }

    wrun clip
}

#####

$ clip -o

$ echo text | clip
```

### 2. Run Windows programs as Administrator.

```
wsudo() {
    /init cmd /C c:/path/to/wsl-terminal/tools/runas.js "$@"
}

wsudo_ps1() {
    wsudo powershell -NoLogo -c "\"$@;pause\""
}


#####

$ wsudo notepad

$ wsudo_ps1 ls
```

### 3. Use WSL commands in cmd.exe.

```
:: touch.bat
@echo off
@set PATH=%PATH%;c:\windows\Sysnative
bash -c "touch %*"

#####

> touch a b c

> touch 'a b' 'c d' e f
```
