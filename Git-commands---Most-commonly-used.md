### Getting Started with Git Repository

=> git clone https://github.com/{username}/{repo_name}.git


### Common Commands
=> git init //initialze git repository

=> git add --all

=> git commit

=> <ESC> :wq! 

/* Below line is the Shortcut to avoid above 3 lines */

-> git commit -a -m 'committing new changes'

=> git push origin master

**-------------.gitignore--------------------**

=> Add .gitignore file

=> specify the files which are not supposed to be committed

**------------git branching-------------------**

=> git branch myBranch 		// Create a new branch

=> git checkout myBranch  	// To switch to myBranch branch 

=> touch index.css 			// Add a new file in the branch

=> git add .				// Adding the changes to commit

=> git commit -m 'added new file' // Committing changes in the branch. This will not commit in master

=> git merge myBranch // To merge myBranch in master

**-----------git merge conflict resolution-------**

_~> Solution-1 <~_

=> git merge myBranch

/* Resolve merge conflict manually in the files and commit */

=> git commit -a -m 'commiting changes'

_~> Solution-2 <~_

=> git mergetool // It requires a merge-tool like winmerge or kdiff installed in the System

**-----------Stashing Changes-----------------**

=> git add .

=> git stash

-> Do anything

=> git stash apply // git retain uncommitted changes 

**-----------Pull Remote Branch-----------------**

=> git checkout -b remote-br1 origin/remote-br1

