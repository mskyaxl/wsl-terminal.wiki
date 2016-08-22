### 1. Write to the clipboard in WSL.

```
alias clip="wrun clip"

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


