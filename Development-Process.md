* All work should be done in a branch that corresponds to the number of the github issue. 
* Sprint branches should be name after the sprint. For example, sprint_1 would be the first sprint branch.
* Feature branches should be named after the issue number. For example, 11_description_of_branch (github issue 11 with descriptive name)

## Working on a feature

1. Create a feature branch from the sprint branch your github issue is associated

`$ git co -b s1-i15_description_of_branch sprint-1`

2. Add feature to the code 
3. Commit to branch and include the issue number in the [commit message](https://chris.beams.io/posts/git-commit/)
4. Push your branch to github often (good to have it backed up)

`$ git push -u origin s1-i15_description_of_branch`

5. When the code is ready to be merged into the sprint branch, open a pull request and reference the issue number (for example "#15" in the pull request message).
6. Make sure the pull request is posted into the vivo-scholar slack channel for someone to review.