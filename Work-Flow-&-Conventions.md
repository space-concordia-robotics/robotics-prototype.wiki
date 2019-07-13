## General git work flow
- If you haven't already, clone the repository with `git clone https://github.com/space-concordia-robotics/robotics-prototype.git`
- Create a new branch based off what you're working on (see [Feature branches](#1) for more details about this step).
- Make some changes (i.e edit and save your changes to the current code)
- Stage your files for changes
-- Use `git status` to see files ready to be staged.
-- Use `git add <filename>` to add files to staging area
- Commit your changes
-- `git commit -m "Add new feature X"` (try to keep the commit messages one sentence, start with capital and make sure to write in present tense)
- push your commit(s) to the remote repository
-- `git pull` - always pull before you push (potentially resolve merge conflicts)
-- `git push` - push your commit(s)

## Pull requests
One of the main points of using git is to work on software in teams and effectively collaborate with each other. In our case it means when people work on their branches, after they think they are done with the coding for the feature they must open a pull request so that it can be reviewed by other members before merging the new code into master. A lot of the times a simple static review of the code (just reading it, not running it) can be very helpful in terms of maintaining the quality of new code being merged into master. At the very least the person reviewing the pull request should actually read _all the changes_. I recommend starting by looking at the series of commits, then to review the actual changes to the code. If possible, the reviewer should actually run and test the code. Ideally the developer opening the pull request should provide some unit tests for their code so that they can be reviewed/tested by the reviewer.

## <a name="1"></a> Feature branches
When working on a feature, first create your new branch off of master:
- Make sure you're on master, type `git branch` you should see a `*` symbol in front of `master`.
- If you're not on master you can switch to it via `git checkout master`.
- Create your branch with `git branch <newbranchname>`
- Switch to your new branch with `git checkout <newbranchname>` 

Remember to always `git pull` before you `git push`!
Once you are done with your task, create a pull request for your branch.

### Slack Github commit spam channel
Additionally, in Slack we are using a Github integration for the channel #robotics-git, where we can see the commits of members when they are pushed. The only caveat is that whenever a new branch is created the list of branches that are being tracked need to be manually updated. To do this you need to have the proper administrative rights. Assuming you have this right, go find `Customize Slack` after clicking on the top left corner in slack. Then click to `Configure apps`, next click `Github Notifications`, click `Edit configuration` icon for `robotics-prototype`, under `Repositories` with `robotics-prototype` selected, in the input field on the right of it append to the list a comma with a space, followed by the name of the newly created branch.

## Naming conventions
### Branch names
Every feature branch should have a corresponding issue. If there isn't one, create one for your branch.
Every issue is automatically assigned an id number, thus branch names should be all lower case, dash separated and end with the corresponding issues id number.

Example: 

`enable-controls-34`

`disable-controls-35`

### Commit messages
Try to keep commit messages relatively short and concise, describing the changes you are introducing with it
to the state of the project. Add the issue number(s) related to your commit (if applicable) at the start of the commit.
You can separate your commit into two sections, the title (brief summary of the changes to the state) and the description (optional extra clarification). Begin the title with a capital and keep it in present tense (this saves 1-2 chars).

Example:
Assuming there are two issues (13, 20) this commit is related to
`git commit -m "[#13][#20] Update feature X to include Y and remove Z"`

To make a commit with both a title and description you can either do it by `git commit` which will open your default text editor or by using the `-m` flag but and pressing enter to go to next line before finally closing the message with `"`.

```
git commit -m "[#33] Add commands for rover listener
> 
> List of commands added:
> z --> stop all motors
> o --> reset angle values
> q --> terminate the script
> a --> get debug messages
> p --> ping rover MCU
> "
```

Note that the title and description are separated by an empty line, and while the title must be in present the description may be in any tense.

You may also use `git commit --amend` to open up the most recent commit message in the default text editor. Ideally you want to use this functionality before pushing said commit.

## Python

Please see the [formatting guide](https://github.com/space-concordia-robotics/robotics-prototype#formatting-guide) on how to setup a linter and auto-formatter (pylint and yapf, respectively).

## JavaScript

We follow the [standard](https://github.com/standard/standard/blob/master/RULES.md) conventions, there exists an auto-formatter package in atom called `atom-standard-formatter` which automates this.