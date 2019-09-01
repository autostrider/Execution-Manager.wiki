## Initial setup
```
git config --global user.name "John Doe"
git config --global user.email johndoe@example.com

Difftool
# Add the following to your .gitconfig file.
[diff]
    tool = meld
[difftool]
    prompt = false
[difftool "meld"]
    cmd = meld "$LOCAL" "$REMOTE"

Merge tool
# Add the following to your .gitconfig file.
[merge]
    tool = meld
[mergetool "meld"]
    cmd = meld "$LOCAL" "$BASE" "$REMOTE" --output "$MERGED"
```
## Clone with submodules
```
git clone --recursive https://github.com/autostrider/Execution-Manager.git
```
## Build
```
mkdir build && cd build
```
## make users
```
cmake ..
make em
bin/em
```
### ninja users
```
cmake -GNinja .. 
ninja em
bin/em
```
All compiled executable files are in the `bin` folder
## Test
```
(make|ninja) em_test_run
```
## With parameters
### make users
```
make em_test_run TESTFLAGS=--gtest_filter=<test_suite>.<test_case>
```
### ninja users
```
TESTFLAGS=--gtest_filter=<test_suite>.<test_case> ninja em_test_run
```
### with environment variable
```
export TESTFLAGS=--gtest_filter=<test_suite>.<test_case>
(make|ninja) em_test_run 
```
### manually
```
(make|ninja) em_test
bin/em_test --gtest_filter=<test_suite>.<test_case>
```
## Global .gitignore
Don't clutter up project `.gitignore` with unnecessary stuff like IDE configs, logs, etc.  
Use global `~/.gitexcludes`
```
git config --global core.excludesfile ~/.gitexcludes
```
### Contribution
```
git ls-files | grep -v tools | xargs -n1 git blame --line-porcelain | sed -n 's/^author //p' | sort -f | uniq -ic | sort -nr
```

