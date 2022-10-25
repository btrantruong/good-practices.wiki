
In large collaborative projects, it's important that members can write code in parallel without interfering with the functioning, aka production code. Github branching model allows teams to do this via ``branching", which creates an isolated environment where contributors can make changes without having to worry about messing up other people's work. This is the gist for this workflow: you make the environment (by branching), make whatever changes you want, then suggest your work to the repo by making pull requests. 

Below is the summary on how to do this. You can also learn more about branching with [this documentation by Github](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-branches#about-branches)
 
- Clone this repo to your local machine using: `git clone https://github.iu.edu/NaN-team/midterm2022.git <folder-name-on-local>`
The branch in production is usually the default, i.e. `master` or `main` is just like other branches. Git by default checkouts to this branch when you first clone a repo.
- Create new branch for the issue you're working on, i.e: url-extraction & checkout to work on that branch.
This command does both at the same time: `git checkout -b <branch-name>`. Once a branch is created, you can use `git checkout <branch-name>` (without the -b flag) to switch to that branch. Before doing work on your branch, always make sure your local repo is up-to-date with latest code in the repo by pulling from the remote: 
`git pull origin master`

- Write code, make commits & push as usual. These new changes will only be applied to that branch where you've pushed to. 
`git push origin <branch-name>`

- After you're happy with your work, merge them into the main branch by making a pull request (PR). 
There are many ways to create a pull request (through CLI, Github.com or in your IDE). The easiest way is to use github interface. Check out a visual guidance [here](https://yangsu.github.io/pull-request-tutorial/). Basically there are 3 main things: 
  1. choose the branch you want to merge
  2. choose the branch that's the base, usually this is master/main
  3. describe the changes you're proposing. 

After creating a PR, you'll be showed a high-level summary of the difference between your branch and the repo's base branch. You'd want to add a summary of the proposed changes, @mention, add label, milestones, etc. People can review changes, add comments, pull your topic branch and make additional commits.


Other useful commands (to be updated): 
- `git branch` shows what branch you're on

- `git branch --set-upstream-to <remote-branch>` set the default upstream for the current branch.
 A convenient shorthand for `--set-upstream-to` is `git push -u origin local-branch`
- Delete local branch and remote branch: 
  `git push -d <remote_name> <branchname>`
  `git branch -d <branchname>` 
- One command to prune branches that are no longer on remote:
  `git fetch -p && for branch in $(git for-each-ref --format '%(refname) %(upstream:track)' refs/heads | awk '$2 == "[gone]" {sub("refs/heads/", "", $1); print $1}'); do git branch -D $branch; done`
  Taken from [here](https://stackoverflow.com/a/33548037)

This sets the upstream association for any future push/pull attempts automatically.
For more details, checkout this [detailed explanation about upstream branches and tracking](https://stackoverflow.com/a/10002469/319204).


