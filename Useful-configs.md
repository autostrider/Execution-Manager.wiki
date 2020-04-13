## Initial tools setup
```bash
sudo apt install meld
```

## Initial git repo setup

### user setup
```
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com
```

### useful .gitconfig update.
```
[diff]
    tool = meld
[difftool]
    prompt = false
[difftool "meld"]
    cmd = meld "$LOCAL" "$REMOTE"
[core]
    editor = gedit
[merge]
    tool = meld
[mergetool "meld"]
    cmd = meld "$LOCAL" "$BASE" "$REMOTE" --output "$MERGED"
```

## Useful terminal stuff

Open ~/.bashrc file using a text editor and add the following lines in the end:
```bash
alias repo='cd ~/Execution-Manager'
alias gs='git status'
alias gb='git branch'
alias gc='git checkout'
alias up='cd ..'

parse_git_branch() {
     git branch 2> /dev/null | sed -e '/^[^*]/d' -e 's/* \(.*\)/ (\1)/'
}

export PS1="\u@\h \[\033[37m\]\w\[\033[36m\]\$(parse_git_branch)\[\033[00m\] $ "

```