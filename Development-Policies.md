## Development Workflow
Using a Trunk Based Development with short-lived feature branches merged to master via Github Pull Request (PR).  
That approach implies that there must be some [Continuous Integration](https://help.github.com/en/actions/automating-your-workflow-with-github-actions/about-continuous-integration) running on the master branch.  

## Simple Rules
- No commit directly to master (our trunk) is permitted
- Merge to master branch using PR reviewed by other developer
- Feature branch must live for not more than one day and deleted right after the PR is merged    

![trunk-branches](https://vidyasagarpogiri.files.wordpress.com/2017/11/1.png)

## Some References
https://trunkbaseddevelopment.com/short-lived-feature-branches/  
https://thecodebuzz.com/trunk-based-development-best-practices/  
https://paulhammant.com/2013/04/05/what-is-trunk-based-development/

