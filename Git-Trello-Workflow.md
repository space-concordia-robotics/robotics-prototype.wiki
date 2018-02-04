## Trello
We use Trello cards and lists to manage/assign tasks instead of creating `issues` and moving them around in `projects` on GitHub. To these Trello cards we can link our Github branches/commits, document discussion, include relevant links.

- Operations: https://trello.com/b/ghrD2hXq/robotics-operations

## General git work flow
- If you haven't already, clone the repository with `git clone https://github.com/space-concordia-robotics/robotics-prototype.git`
- Create a new branch based off what you're working on (see [Feature branches](#1) for more details about this step.
- Make some changes (i.e edit and save your changes to the current code)
- Stage your files for changes
-- Use `git status` to see files ready to be staged.
-- Use `git add <filename>` to add files to staging area
- Commit your changes
-- `git commit -m "this is a descriptive commit message"` (try to keep the commit messages one sentence)
- push your commit(s) to the remote repository
-- `git pull` - always pull before you push
-- `git push` - push your commit(s)

## <a name="1"></a> Feature branches
When working on a feature, first create your new branch off of master:
- Make sure you're on master, type `git branch` you should see a `*` symbol in front of `master`.
- If you're not on master you can switch to it via `git checkout master`.
- Create your branch with `git branch <newbranchname>`
- Switch to your new branch with `git checkout <newbranchname>` 

Remember to always `git pull` before you `git push`!
Once you are done with your task, create a pull request for your branch.

### Naming conventions
Every feature branch should have a corresponding Trello card.
Every Trello card is automatically assigned an id number, which you can find in the URL of any card.
Thus branch names should be all lower case, dash separated and end with the trello card id.

Example: 
https://trello.com/c/aB7bLMUD/16-create-test-gtk-program-to-display-camera-feed-usb-connected
In this case, the id of "create test gtk program to display camera feed usb connected" is 16.
The name of the branch ideally would be `create-test-gtk-program-to-display-camera-feed-usb-connected-16`.
The branch doesn't necessarily have to be name the same as the corresponding Trello card.
