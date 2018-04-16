## GIT Help
***

### In case a submodule has been added in a branch
```
git clone https://github.com/msylvestre/workbench.git --recursive
cd workbench
git checkout 1-5-stable
git submodule init
git submodule update
```