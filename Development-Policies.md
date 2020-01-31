## Development Workflow
Using a Trunk Based Development with short-lived feature branches merged to master via Github Pull Request (PR).  
That approach implies that there must be some [Continuous Integration](https://help.github.com/en/actions/automating-your-workflow-with-github-actions/about-continuous-integration) running on the master branch.  

## Simple Rules
- No commit directly to master (our trunk) is permitted
- Merge to master branch using PR reviewed by other developer
- Feature branch must live for not more than one day and deleted right after the PR is merged    

![trunk-branches](https://vidyasagarpogiri.files.wordpress.com/2017/11/1.png)

## How-To
That development flow would be something lke this:

1. First, you need to create an [issue at github](https://github.com/fmandelli/findagig/issues). The purpose in only to track and relate every change in the code base with something. Every created issue has its own number. Pay attention to this id, you're going to need it soon.
2. At the command line, create a branch where all the changes to resolve the issue would be. Supposing that the issue id is **#11** and is related to _"Create data base connection pool"_, that git command would be `git checkout -b 11-db-pool`
3. After that, you are using this new branch (check with `git status`) and all the changes could be done there without worries. But, remember, this only exists locally, Github doesn't know anything about it.
4. When the changes are done, you have to add it (`git add .`) and then commit locally (`git commit -m "change is done"`) 
5. Is time to push your changes remotely. For that, first pull any master update to your branch (`git pull origin master`) and then pushes your private branch with `git push origin 11-db-pool`.
5. Your branch can be merged to master. You have to go to Github interface and create a [Pull Request](https://github.com/fmandelli/findagig/pulls) (PR). Somebody has to approve your change and then the merge to master can be done.

 

## Some References
https://trunkbaseddevelopment.com/short-lived-feature-branches/  
https://thecodebuzz.com/trunk-based-development-best-practices/  
https://paulhammant.com/2013/04/05/what-is-trunk-based-development/

