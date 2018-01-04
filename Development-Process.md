##  Branching and Pull Requests

### Main Branches

The repository is organized according to feature branches. The `master` branch is reserved for near final code; it is where code will be pulled from for deployment to an Amazon Web Services EC2 instance. A development branch, `dev`, is used for continuous integration. Code in `dev` is unit and integration tested before being merged into `master` with an approved pull request.

### Feature Branches

During development, team members will not push code directly into the `dev` branch. Rather, team members will create branches for each feature they wish to add to the project, and these will be merged into `dev` with an approved pull request.

#### Branching Process

Team members will keep their code up to date with the most recent development build of the project by pulling frequently from the `dev` branch. When a team member wants to add a feature branch to the project, they will do so branching off of `dev`. The following is a rough process for how to do so.

```
git checkout dev
```
The `checkout` command is used to enter the `dev` branch

```
git checkout -b featurename dev
```
The `checkout` command is used with the `-b` flag in order to create a new branch with a name given after the `-b` flag. The name of the branch to be used as a base if given after the name of the branch to be created. This command gives us a branch with the name `featurename` which is a subbranch of the `dev` branch.

```
git add filename
git commit -m "Descriptive commit message"
```
After the teammate adds files into their feature branch, they use the `add` command to add the file into the index, and the `commit` command to stage the contents of the index. Commit messages should always be useful and descriptive of the commit's contents.

![](https://i.imgur.com/fdjpjQl.png)

```
git push origin featurename
```
After the changes have been committed to the branch, this command is used to push the local branch up to the GitHub repository