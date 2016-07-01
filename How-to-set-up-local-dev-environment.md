# Necessary tools
In order to work on this project you'll need:

* A code editor or IDE (Atom, Web Storm, Notepad++, etc)
* Node v5.10.1 or newer
* A git client (GitHub Desktop, SourceTree, git on the command line, etc)
* A github account

# Getting set up
Once you've installed the software above can you use your git client to clone the project from https://github.com/nathan-bedford-software/audio-message-player.git.  After that's done you'll need to run 'npm install' from the root folder of the project to install the necessary components.

Once that's done, you should be able to launch the dev web server by running 'node serve'.  That will start a small web server that serves up the 'index.html' page in this app.  Now, you can use your favorite code editor to edit the app, and you can just refresh the webpage to see your changes.

# Dev workflow
We use the [gitflow](https://datasift.github.io/gitflow/IntroducingGitFlow.html) model.  To add a new feature, create a branch off of the 'develop' branch, with a name like so: 'feature/name-of-feature'.  We should be able to track features and bug fixes back to issues in GitHub, so the name of the issue is a good name for "name-of-feature".\

After you've finished developing the feature, push that branch back to the server repo and create a pull request to get it to develop.  After the PR is done your code will be in the 'develop' branch.

