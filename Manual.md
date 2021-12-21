## General instructions

To use Amandus, the user must have a user account and must be logged in. 
The navigation bar has buttons for registration, logging in, and editing. The preferred visual appearance can be toggled between light mode and dark mode by using a switch in the right corner of the navigation bar.

### Registration and login 
Buttons for both registration and login lie in the right corner of the navigation bar. 
The registration form requires choosing a strong password.

## Choosing a version control platform repository to edit
By navigating to the `repositories` view the user may select any repository from the version control platforms he is currently signed into. By clicking on the repository link the user will be directed to the version control platform in question. By clicking the link `edit in Amandus` user may open the repository through Amandus for editing. The repository will either be cloned to Amandus or if the user has already visited the repository through Amandus: the latest local version will be shown. The repository will open in the edit view.

## Editing files

The edit view consists of a file tree viewer on the left side of the page and a text editor on the right.
Below the editor, there are buttons to pull from and push to remote. Additionally, there are buttons for resetting either the given file or the whole repository to the latest commit.

A text will show which version control platform is in currently question.
A file can be chosen for editing from the file tree. Open the folders and files by clicking on them.
The file appears in the editor.

When editing files, Amandus will periodically autosave the changes to local memory. The file tree viewer will indicate which files have been locally modified by the user and have not been committed to the remote repository. 

## Saving changes to the remote repository

* By clicking the `save` button the user can choose which of the locally edited files to add to the commit to push to the remote repository in the version control platform in question.

* When saving changes, Amandus offers to push onto an existing branch or create a new branch directly from Amandus. See git documentation on more about branches. The user can see the current branch at the top of the file tree.

### Merge conflicts 
Sometimes the same file has been edited by multiple users, resulting in conflicting changes. In this case, Amandus will inform the user of the encountered conflict. The user is prompted to either push changes to a new branch or solve the merge conflict in Amandus. If the latter is chosen, a difference editor is opened, with the current changes on the left side and the incoming changes on the right side. Shortcut buttons on top of the files are useful for quick work, but the file on the right can also be edited manually. After the wished changes are applied, clicking merge at the bottom finalizes the changes. The file is saved locally and pushed to the remote repository.

A merge conflict may occur either on pushing to the remote or on pulling from the remote. In the case of pulling the user may choose whether to discard the local changes, thus resetting the repository to the latest commit, before pulling, or to pull and solve the merge conflict in Amandus. In both push and pull cases there may be several conflicting files and user may see the conflicted files indications in the file tree view. User has to solve all the files before he is allowed to commit the solved merge.