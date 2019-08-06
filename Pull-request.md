# How to make changes to the master
### Create a new feature branch
```
git checkout -b feature/test_feature
```
`feature/<task-name>` - used for regular development branches  
`bug/<task-name>` - used for bug fix branches

### Rebase to master
```
git rebase master
```
Or interactive rebase to squash some of your smaller commits into a small number of larger more cohesive commits.
```
git rebase -i master
```
### Push feature branch to GitHub
```
git push -u origin feature-test_feature
```
### Pull request 
Go to GitHub and create a pull request.  
Don't forget to add reviewers, labels and a corresponding description.

![Create pull request](https://i.imgur.com/BHMe2gO.jpg)

After successful reviewing and building, you can merge a pull request.

![Merge pull request](https://i.imgur.com/SzTKaFF.jpg)

It is better to delete the unnecessary feature branch.

![Delete feature branch](https://i.imgur.com/JSxBZp2.jpg)
### Clean-up
Checkout to master, pull latest changes with pull request merge and delete the local feature branch
```
git checkout master
git pull
git branch -d feature-test_feature
```