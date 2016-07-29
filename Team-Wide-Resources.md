## Team Wide Resources
### Communication


### Collaborative Tools
#### Git
Our Git style is a combination of a few different philosophies. For one, we mostly follow the [Feature Branch Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/feature-branch-workflow).  We follow a strict [Commit Message Style Guide](https://udacity.github.io/git-styleguide/) written by Udacity.  Finally, for everything else, we follow this [Git Style Guide](https://github.com/jonathanong/git-style-guide). 

We have established pre-commit hooks to prevent poor practices when committing to the main repositories for our projects.  If you have any trouble submitting commits that follow the best practices, please let us know!

#### Feature Branching Overview
The above referenced guide to the feature branch and the [centralized](https://www.atlassian.com/git/tutorials/comparing-workflows/centralized-workflow) git workflows speak to the main goals and concepts of working successfully in a distributed software team.

To clarify a bit about what this looks like in practice, generally each repository will have one Master branch that is always the source of truth.  During a typical development session, a developer will work on an isolated feature or set of features. When doing so, the developer will start the session with a localized copy of the main repository.

### Example Git Workflow
1.  Pull the remote master branch down to your local computer. `git pull origin master`.  
  * One impediment to this would be if you have files that have not been staged or commit into a branch.  This is one reason it's important to commit often and at regular intervals throughout the day.
2.  When your local branch has been updated from the remote master branch, it is then safe to branch into your feature branch.  An example of a command to [create a branch](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell): `git checkout -b feat_rc_feature_name`
  * To clarify, the name of your branch has the following anatomy
```
feat - indicating that it is a feature branch (See below for other possible prefixes).
rc - your initials, to indicate that you were the primary developer working on the branch
feature_name - a snake case name of the feature(s) that is/are being implemented by the branch.
```
* Similarly, you may prefix the branch name with any of the allowed commit message types as indicated in the [Udacity Git Style Guide](https://udacity.github.io/git-styleguide/), i.e. fix, docs, chore are common for non feature branches.

3. Throughout the development of said feature, commit often with descriptive messages that match the [style guide](https://udacity.github.io/git-styleguide/).
4.  When you feel that your feature has been significantly implemented, or it is a natural breaking point (say at the end of a day), you may submit a request to pull your code into the master repository.  

The workflow for submitting a Pull Request is as follows:

1. First and foremost, in order to avoid the possibility of a merge conflict within the Master branch, you will be asked to fetch the remote master branch `git fetch origin master`

2. Next, merge the Master branch into your branch by running `git merge master` while being checked out on your local feature branch.
3.  Fix any merge conflicts while still checked out in your feature branch. 
  * If you require help during this process the first few times, please contact your section leader / mentor.

4. Once the master branch is merged into your local branch, you can submit a Pull Request on github and both our automated git hooks and a QA team member will review your code to ensure it meets quality standards before we pull it into the Master branch.

It's understandable if this process is bewildering to you the first time around.  Team leaders and mentors will be there to guide you through the process and if you need to, please review the Udacity [How to Use Git and GitHub](https://www.udacity.com/course/how-to-use-git-and-github--ud775) course.

### Documentation
- Issue Tracker
- Wiki
- Readme
- Self documenting code