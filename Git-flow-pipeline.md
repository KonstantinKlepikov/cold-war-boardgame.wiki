1. create issue in repo
2. get local and create issue branch local
3. get to local flow branch and get actual data (for example `git checkout func-test`, then `git fetch`, `git pull`)
4. merge local issue with flow branch -> `checkout <issue-local-branch>` `git merge func-test`
5. -> work on tasks and push difference: 'git status`, 'git add .`, `git status`, 'git commit -m "some comment"`, `git status`, `git push`
6. when work on this issue is done, get to repo and merge issue with flow -> make pull request from issue branch to flow branch
7. when you ready for release - make merge from flow to main: make pull request from func-test to main