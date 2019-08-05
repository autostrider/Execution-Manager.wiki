# How to make changes to master
### Create new feature branch
```
git checkout -b feature-test_feature
```
### Rebase to master
```
git rebase master
```
Or interactive rebase to squash some of your smaller commits into a small number of larger more cohesive commits.
```
git rebase -i master
```
### Push feature branch to github
```
git push -u origin feature-test_feature
```
### Pull request 
Go to github and create pull request.  
Don't forget to add reviewers, labels and a corresponding description.

![Create pull request](https://i.imgur.com/BHMe2gO.jpg)

After successful reviewing and building, you can merge a pull request.

![Merge pull request](https://i.imgur.com/SzTKaFF.jpg)
### Clean-up
Checkout to master, pull latest changes with pull request merge and delete local feature branch
```
git checkout master
git pull
git branch -d feature-test_feature
```