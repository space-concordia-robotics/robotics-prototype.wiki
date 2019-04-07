## Software Architecture Document
Please consult this document and feel free to suggest edits using comments wherever necessary:
[Software Architecture Document](https://docs.google.com/document/d/1QEaR5sP7aWUMgJukAuCMeTT6QKM80vOXxO7XymeWWns/edit)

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

## <a name="1"></a> Feature branches
When working on a feature, first create your new branch off of master:
- Make sure you're on master, type `git branch` you should see a `*` symbol in front of `master`.
- If you're not on master you can switch to it via `git checkout master`.
- Create your branch with `git branch <newbranchname>`
- Switch to your new branch with `git checkout <newbranchname>` 

Remember to always `git pull` before you `git push`!
Once you are done with your task, create a pull request for your branch.

## Naming conventions
### Branch names
Every feature branch should have a corresponding Issue (if there isn't one, create it).
Every issue is automatically assigned an id number, thus branch names should be all lower case, dash separated and end with the corresponding issues id.

Example: 

`enable-controls-34`

`disable-controls-35`

### Commit messages
Try to keep commit messages relatively short and concise, describing the changes you are introducing with it
to the state of the project. Add the issue number(s) related to your commit (if applicable) at the start of the commit.

Example:
Assuming there are two issues (13, 20) this commit is related to
`git commit -m "[#13][#20] update feature X to include Y and remove Z"`

## Python

Please see the [formatting guide](https://github.com/space-concordia-robotics/robotics-prototype#formatting-guide) on how to setup a linter and auto-formatter (pylint and yapf, respectively).