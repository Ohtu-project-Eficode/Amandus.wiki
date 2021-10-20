## General instructions

To use Amandus, the user must have a user account and must be logged in. 
The navigation bar has buttons for registration, logging in, and editing. The preferred visual appearance can be toggled between light mode and dark mode by using a switch in right corner of the navigation bar.

### Registration and login 
Buttons for both registration and login lie in right corner of the navigation bar. 
The registration form requires choosing a strong password.

## Editing files

Before the user can edit files, the user is prompted to choose a repository from a version control platform.
The edit view consists of a file tree viewer on the left side of the page and a text editor on the right.
Below the editor, there are buttons to pull from and push to remote.

 A text will show which version control platforms are currently connected.
A file can be chosen for editing from the file tree. Open the folders and files by clicking on them.
The file appears in the editor.

## Saving changes to GitHub 

* Before saving to Github is possible, the user must be connected GitHub. 
Being logged in with an Amandus account only is not enough. 
Connecting to GitHub is done through the Connections page found in the navigation bar and choosing the button "connect Github". 
It is best practice to make sure you have connected to GitHub before you start editing. 
The changes will be saved locally only if not connected to Github.

* When saving changes, Amandus offers to push onto an existing branch or creating a new branch directly from Amandus. See git documentation on more about branches. The user can see the current branch at the top of the file tree.

### Merge conflicts 
Sometimes the same file has been edited by multiple users that result in conflicting changes. In this case, Amandus will inform the user of the encountered conflict. The user is prompted to either push changes to a new branch or solve the merge conflict in Amandus. If the latter is chosen, a difference editor is opened, with the current changes on the left side and the incoming changes on the right side. Shortcut buttons on top of the files are useful for quick work, but the file on the right can also be edited manually. After the wished changes are applied, clicking merge at the bottom finalises the changes. The file is saved locally and pushed to the remote repository.