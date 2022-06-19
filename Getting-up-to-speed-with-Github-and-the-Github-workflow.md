We'll store the repository of our code on Github, and will use it to structure the tasks and communication around the project. Specifically, we'll use the Github Flow workflow. Here are some resources for understanding this:

- [Understanding the GitHub Flow](https://guides.github.com/introduction/flow/)
- [Mastering Issues](https://guides.github.com/features/issues/)
- [Mastering Markdown](https://guides.github.com/features/mastering-markdown/)

The Gentzkow and Shapiro RA manual describes the workflow [here](https://github.com/gslab-econ/ra-manual/wiki/Workflow).

Basically, the workflow will be as follows:

#### 1. Create issue
Someone (usually Laurence) will create an issue on Github, describing a task/set of tasks to complete. The branch will usually be assigned to Jack.

#### 2. Make branch
The assignee will make a branch corresponding to that issue on Github. Basically, under "Development", click on **Create a branch**. Select the option "Checkout locally". [More detailed instructions](https://docs.github.com/en/issues/tracking-your-work-with-issues/creating-a-branch-for-an-issue)

#### 3. Checkout branch 
The assignee will then checkout the branch locally. I would recommend using the command line for this. First, navigate to the local project folder (use the `cd` command). Then, use the commands `git fetch origin` and `git checkout branch-name`.

#### 4. Work on issue - make sure to commit!
Then, the assignee can work on the issue on their local machine. They should make regular commits to create a snapshot of the code when they've made some progress. Every commit should have a commit message of the form `#X Description of commit`, where `X` is the Github issue number (e.g. "#123 Make graph of pension membership by ethnicity"). Use the command line to make a commit. Once in the project folder, you first you need to specify which files in the folder to commit (aka stage) using `git add`. `git add -A` will add all changed files in the folder to the commit. Then, the command to commit the staged files is `git commit -m "Commit message here"`. You can also "push" your commits to the branch. It's slightly up to you how regularly you want to do this, but at the very least you need to do it before moving on to step 5 (i.e. once you think working on the issue is complete). Use the command `git push` for this (after adding and committing). While working on an issue, any notes from in-person meetings should be added as comments to the issue on Github.

#### 5. Create pull request 
When work on an issue is complete (and you've committed and pushed it all), the assignee should make a pull request. Do this on Github by selecting the issue branch on the `code` tab of the repository's Github page then clicking `New Pull Request`. The title of the pull request should be `PR for #X: original_issue_title`, where `X` is the Github issue number. The description of the pull request should begin with a line that says `Closes #X`, where `X` is the Github issue number. This will close the original Github issue and create a link in that issue to the pull request. Subsequent lines of the description can be used to provide instructions (if any) to the peer reviewer. The pull request should be assigned to the assignee of the original issue.

#### 6. Peer review
The original assignee (usually Laurence) will then peer review the code. All peer review comments should be made on the pull request itself, not on the original issue. Revision to the code and other files in the repository as part of the peer review process shall be made in the original issue branch (issueXXX_description). The pull request will automatically track changes made in the branch. 

#### 7. Merge 
When peer review is complete, the issue branch should be merged back to `master` using a squash merge. You can do this from the pull request page on Github. Then you can delete the issue branch, both on Github, and locally. To delete it locally, use the command `git branch -d <branch-name>`.

