Welcome to the git_HandsOn wiki!

# Exercise 1 
## Make a new branch called fix and move to it.

To create a new branch 

`git branch fix`

To move to the branch fix

`git checkout fix`

## Fix the seqClass.py script so that it is able to classify correctly any RNA or DNA sequence.

To edit the seqClass.py script we use

`nano seqClass.py`

## Merge the fix branch back to master.

To merge the branches fist we move to the branch where we want the merging to be done.

`git checkout master`

Then we merge the branch fix to it.

`git merge fix`

## Make sure you add comments to explain your changes.

To add the message commenting the changes we use 

`git commit -m ' merge fix upload'`

## Stage and commit the changes on master in your local repository.

`CODE`

## Push your commits on master to your GitHub repository.

`git push`

## Stage, commit and push your changes in the fix branch to your GitHub repository.

`git state`





## Extra: Together with a classmate, collaborate using Git and GitHub to create and modify a python script that computes, given a DNA or RNA sequence, the percentage of each nucleotide.
