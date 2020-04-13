## Initial tools setup
```bash
sudo apt install git
sudo apt install g++
sudo apt install cmake
sudo apt install ninja-build
sudo apt install libjson-perl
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

## Config **systemd** services

When you run CMake, all service files will be installed in `$XDG_RUNTIME_DIRECTORY/systemd/user`. In order to apply changes run:
```bash
systemctl --user daemon-reload
```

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
