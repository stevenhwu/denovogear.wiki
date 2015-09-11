Squashing a branch before Issuing a pull request
================================================
 1. Review log and write comprehensive commit message
 2. Squash branch and add commit message to beginning of log
```
git checkout feature/xyz
git rebase -i develop
```
 3. If needed issue `git mergetool -t meld` to resolve issues.  And `git rebase --continue` to continue