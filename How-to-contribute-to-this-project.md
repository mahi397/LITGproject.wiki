* Install git cli 
* There are two versions of a Git project: local(the one on your machine) and remote(the one on GitHub, here for example). 
* To create a local clone of this Git project, launch your terminal and type:
`git clone https://github.com/mahi397/LITGproject.git`
* Check if your remote repository is the one where you want to push the changes:
`git remote -v`
* We will be contributing to separate branches,for example `dev_mahima` and merging the final changes into master.
New branches can be created via : `git branch branchNameyouwant`
* Switching to a branch: `git checkout branchName`
* Adding your changes to the branch: 
1. `git add .`
2. `git commit -m "commit message"` (The commit messages could be a little descriptive for over-viewing, later).
3. `git push -u origin branchName`
* If you want to merge your changes to the master, make a Pull request.
We've made the changes to our branch, say `dev` and now want to merge it into the `master`.   <br>
It's simple:
Click on `New Pull Request`. We can compare across branches and forks or both. 
The base is whatever branch and fork you want to merge into.
* Make sure everyone has `reviewed` the Pull request, before merging it into the `master`.
 

Woo!

