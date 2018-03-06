# Overview

[OSS (Open-source Software)](https://en.wikipedia.org/wiki/Open-source_software) is often worked on by diffuse groups of people on platforms for hosting [git](https://git-scm.com/) repositories like [GitHub](https://github.com/). Contributors depend on the project itself, sometimes having a core team producing much of the work, enhanced by numerous netizens who use the software, or who just want to "give back" to the OSS community. 

One standard workflow for contributing to projects on GitHub involves a central repository (repo) where the source version of the code is kept, from which contributors "fork" their own version. Contributors "clone" their forked repo down to their local machine, then make changes and push those changes back up to their forked version.

Once the changes are ready to be incorporated back into the central repo, the contributor will submit a "Pull Request" (PR) on the GitHub page for that repo. The PR will undergo review by peers who are central contributors with the right access settings, and once approved, the PR will be merged into the central codebase. Contributors can pull down changes from the central repo to their forked version to keep it up to date.

Here's a high level diagram of what this looks like.

![PR flow diagram](https://docs.rhodecode.com/RhodeCode-Enterprise/_images/pull-request-flow.png)
_Image credit: [RhodeCode](https://rhodecode.com/)_

# Workflow Steps
To make a contribution of your own, follow these 7 steps:

1. Firstly (assuming you haven't done this before) create a "fork" from the central repo
    - [this GitHub guide](https://guides.github.com/activities/forking/) will explain how
1. Clone down a copy of your new repo (the fork you just created) to your local machine
    - [another GitHub guide](https://help.github.com/articles/cloning-a-repository/)
1. Make the changes you want (in the appropriate branch) using atomic changes, each captured with a meaningful commit message
1. Push the changes up to your repo
1. When you're happy (or would like a review), head back to the central repo and create a PR
    - [yet another guide](https://help.github.com/articles/about-pull-requests/)
1. Someone will review your PR, perhaps adding feedback via comments. Of course we can also discuss the code on Slack. When all is well, the PR will be merged into the main codebase.
1. Party

# Closing

Note that this workflow does not explain git branches in detail. In general, you should be sure to be completing work on the appropriate branch locally and mindful of which branch you choose as your target for a PR. For more reading on git branches, refer to [the documentation](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell).

While this process might seem like a fair bit of work, it's very worthwhile. Professional development teams use this workflow to manage the complexity associated with large projects. Once you get used to it, each step is very quick and the overhead is tiny compared with the actual time spent developing features.

For another perspective here is Atlassian's [detailed guide](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow) on the forking workflow.

Also check out the concise cheatsheet and tips in [this gist](https://gist.github.com/Chaser324/ce0505fbed06b947d962) by [Chase Pettit (Chaser324)](https://github.com/Chaser324).