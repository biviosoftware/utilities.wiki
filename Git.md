## Merging a branch into master

Branch `xyz` needs to be merged into the master. You do this:

```
git checkout xyz
git checkout master
git merge xyz master
# There may be conflicts. Search for >>> or use the git mergetool
# If there are differences to xyz, then 
# git commit -am 'merged xyz into master'
git push

```
