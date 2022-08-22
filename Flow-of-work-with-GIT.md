### Branch naming convention

`<type>/<taks_number>-<description>`

types: 
- `feature/...` - new functionality
- `bugfix/...` - bugfixes
- ...?

### Commit naming convention

`<type>: <task_number> <description>`

types:
- feat - new functionality
- fix - bugfixes
- refactor - refactoring without behavior changes
- other

### Feature Branch Management
Steps to keep clean branch flow. <br>
What to do if you have in-work changes and a new merge appeared on develop branch
```Bash
git switch develop - Switch to develop branch
git pull develop - Get changes on develop branch
git switch [myfeaute_branch] - Change the active branch to your feature branch
git rebase develop - Rebase your branch on top of develop branch
git push origin [myfeaute_branch] --force - Update your branch on Github
```
---

Useful links:
- https://stormit.pl/git-flow/#git-flow-branch-master
- https://www.conventionalcommits.org/en/v1.0.0/