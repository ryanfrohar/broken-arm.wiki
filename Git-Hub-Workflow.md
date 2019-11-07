Welcome to the Git-Hub Workflow wiki page! Please follow the workflow below. 

**Cloning the repository:**
* To start working on this repository, a developer would need to clone the remote repository onto their machine. 
* The way this is done: 
  * Open a directory where you would like this project to be cloned. For example: home/user/git-projects/
  * **Command:** git clone https://github.com/ryanfrohar/broken-arm.git
    * This will clone the repository into the directory under a folder /home/user/git-projects/broken-arm

**Creating a Development Branch**
* The workflow goes as follows: The master branch should never be modified directly. A developer will clone the repository and create a development branch. All changes will be done in their respective branch. Once a requirement is achieved, the development branch will get passed through a code review and pushed back into the master branch after Jenkins has ran sanity/unit tests on it. Name your branch based on its requirement. 
* Command: 
  * git pull 
  * git checkout -b name_of_new_branch
  * git push --set-upstream origin name_of_new_branch

**Pushing changes to Development Branch**
* Push changes early and often. 
* Command: 
  * always use "git status" to verify what's happening
  * git add specific-files-you'd-like-to-add
  * git rm specific-files-you'd-like-to-remove
  * git commit --m "Message to accompany the commit, explains changes"
  * git push 
    * push commit to branch











