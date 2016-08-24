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
        wrun c:/path/to/paste.exe
        return
    }

    wrun clip
}

#####

$ clip -o

$ echo text | clip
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

### 5. Open files with spaces in names.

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
        wstart '""' '"'"$@"'"'
        return
    }

    shift
    cd "$dir_name" && wstart '""' '"'"$base_name"'"' '"'"$@"'"'
}


#####

$ run notepad aa\ bb.txt

$ run notepad "aa bb.txt"

$ cmd notepad aa\ bb.txt

$ start aa\ bb.txt
```

Or apply a patch to wrun.c (in cbwin):
```
@@ -968,14 +985,15 @@ int main(int argc, char *argv[])
         string_append(&outbash_command, "\nrun:cmd /C ");
         break;
     case TOOL_WSTART:
-        string_append(&outbash_command, "\nrun:cmd /C start ");
+        string_append(&outbash_command, "\nrun:cmd /C start \"\" \"");
         break;
     }

     bool sep = false;
     for (int i = 0; i < argc; i++) {
-        if (sep) string_append(&outbash_command, " ");
+        if (sep) string_append(&outbash_command, " \"");
         string_append(&outbash_command, argv[i]);
+        if (sep || tool == TOOL_WSTART) string_append(&outbash_command, "\"");
         sep = true;
     }
     string_append(&outbash_command, "\n\n");
```

And then:

```
alias run=wrun
alias cmd=wcmd

start() {
    [ "${1:0:4}" = "http" -o "${1:0:4}" = "www." ] && {
        wstart "$@"
        return
    }

    shift
    cd "$dir_name" && wstart "$base_name" "$@"
}
```

### 6. Open files (for reading) in VolFs.

Apply a patch to wrun.c (in cbwin), replace `username` with yours.

```
--- ../wrun.c   2016-08-23 08:14:13.943905100 +0800
+++ wrun.c      2016-08-21 08:49:57.587972700 +0800
@@ -128,6 +128,23 @@ static char* agetcwd()
         sz *= 2; if (sz > MY_DYNAMIC_PATH_MAX) sz = MY_DYNAMIC_PATH_MAX;
         buf = xrealloc(buf, sz);
     }
+
+    if (strncmp(buf, "/home/", 6) == 0) {
+        const char* rootdir = "/mnt/c/Users/username/AppData/Local/lxss";
+        char* newbuf = xmalloc(sz + strlen(rootdir));
+        strcpy(newbuf, rootdir);
+        strcat(newbuf, buf);
+        free(buf);
+        buf = newbuf;
+    } else if (strncmp(buf, "/mnt/", 5) != 0) {
+        const char* rootdir = "/mnt/c/Users/username/AppData/Local/lxss/rootfs";
+        char* newbuf = xmalloc(sz + strlen(rootdir));
+        strcpy(newbuf, rootdir);
+        strcat(newbuf, buf);
+        free(buf);
+        buf = newbuf;
+    }
+
     return buf;
 }
```

### 7. Use WSL commands in cmd.exe.

```
:: touch.bat
@echo off
@set PATH=%PATH%;c:\windows\Sysnative
bash -c "touch %*"

#####

> touch a b c

> touch 'a b' 'c d' e f
```

### 8. Play music and video.

[Download mpv](https://mpv.srsfckn.biz/), and:

```
alias mpv="wstart c:/path/to/mpv/mpv.exe"

#####

$ mpv test.mp3

$ mpv test.mp4
```

### 9. Open a direcotry in explorer.exe or Total Commander.

Open in explorer.exe:

```  
# Search start() in this page.

$ start .

$ start dir1/dir2

$ start /mnt/c/dir
```

Open in Total Commander:

```
lxss_pwd() {
    local result="$(readlink -f $PWD)"

    [ -n "$2" ] && result="$(readlink -f $1)"

    if [ "${result:1:5}" = "/mnt/" ]; then
        echo "${result:6:1}:${result:6}"
    else
        echo "$(echo c:/Users/username/AppData/Local/lxss/rootfs$result \
            | sed 's|rootfs/home|home|g')"
    fi
}

tc() {
    (wrun c:/path/to/totalcmd/TOTALCMD.EXE "$(lxss_pwd "$1")" &)
}

#####

$ tc

$ tc dir1/dir2

$ tc /mnt/c/dir
```

### 10. Remove a file or direcotry as Administrator.

```
# Search wsudo() and lxss_pwd() in this page.
wrm() {
    wsudo powershell -NoLogo -c "\"cd '$(lxss_pwd)'; rm '$@' -Recurse -Force\""
}
```

### 11. Open a url in web browser.

```
$ wstart www.example.com

$ wstart http://example.com

$ wstart https://wxample.com
```

