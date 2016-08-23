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

### 2. Run powershell xx.ps1 script with ./xx.ps1.

```
#!/usr/local/bin/wrun powershell

...
```

### 3. Run Windows programs as Administrator.

```
wsudo() {
    wstart c:/path/to/wsl-terminal/tools/runas.js "$@"
}

wsudo_ps1() {
    wsudo powershell -NoLogo -c "\"$@;pause\""
}


#####

$ wsudo notepad

$ wsudo_ps1 ls
```

### 4. Kill Windows processes.

```
alias tasklist="wrun tasklist"

wkill() {
    wrun taskkill /f /im "$1.exe"
}

#####

$ wkill notepad
```

## 5. Open file with spaces.

```
run() {
    local cmd arg
    cmd="$1"
    shift

    for i in "$@"; do
        arg=$arg' "'$i'"'
    done

    wrun $cmd $arg
}

cmd() {
    local cmd arg
    cmd="$1"
    shift

    for i in "$@"; do
        arg=$arg' "'$i'"'
    done

    wcmd $cmd $arg
}

start() {
    dir_name="$(dirname "$1")"
    base_name="$(basename "$1")"
    [ "$dir_name" = "http:" -o "$dir_name" = "https:" ] && {
        wstart "$@"
        return
    }

    shift
    cd "$dir_name" && wstart "$base_name" "$@"
}

###

$ run notepad aa\ bb.txt

$ run notepad "aa bb.txt"

$ cmd notepad aa\ bb.txt

$ start aa\ bb.txt
```
