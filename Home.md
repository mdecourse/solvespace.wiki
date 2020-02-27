Welcome to the solvespace wiki!

git clone solvespace repository with all submodules

    git clone --recurse-submodules https://github.com/mdecourse/solvespace.git

change directory to solvespace.

    cd solvespace

switch to python branch.

    git checkout python

base upon python branch and create a new branch called KmolYuan-python.

    git checkout -b KmolYuan-python python

right now we are at KmolYuan-python branch, git pull the remote python branch from KmolYuan's solvespace repository.

    git pull https://github.com/KmolYuan/solvespace.git python

if no conflicts, switch branch back to python

    git checkout python

use --no-ff method to merge KmolYuan-python branch with current python branch

https://stackoverflow.com/questions/9069061/what-is-the-difference-between-git-merge-and-git-merge-no-ff

    git merge --no-ff KmolYuan-python

Finally, push merged python branch into remote origin

    git push origin python


