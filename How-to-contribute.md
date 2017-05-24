Steps to build on the existing code (on the lines of [this](https://2buntu.com/articles/1459/keeping-your-forked-repo-synced-with-the-upstream-source/) post): 

1. [Fork](https://help.github.com/articles/fork-a-repo/) an up-to-date repository 

2. `Clone` the forked repo to your local machine using

`git clone https://github.com/YOUR_NAME/Recon3D.git`

3. `cd Recon3D`

4. Add your repo (the one you forked) as `upstream` 

`git remote add upstream https://github.com/ORIGINAL_USER_NAME/Recon3D.git`

5. Check if everything is OK

`git remote show origin`

`git remote show origin upstream`

6. When you edit a file, you can see the changes using `git status` and then send them to your GitHub repository using 

`git commit -m "YOUR COMMENTS"`

`git push` 

7. In case you want to update your code, including changes from the upstream folder you forked, the commands are

`git fetch upstream`

`git rebase upstream/master`

`git status`

`git commit` 

8. Enjoy!

Once you're happy with your work and you think it should be included in the master version of the program, you can create a `pull` request at the GitHub profile you used as upstream, as explained [here](https://guides.github.com/introduction/flow/). 