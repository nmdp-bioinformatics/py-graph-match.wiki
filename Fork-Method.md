This is the Fork method. 

# FORK METHOD

1. Log into Github web interface with your username.

2. Browse to the repo at https://github.com/nmdp-bioinformatics/py-graph-match, hit the Fork button

3. Copy the clone URL from the Github web page for the fork (something like https://github.com/username-nmdp/py-graph-match.git)

4. Clone the fork

`
$ git clone https://github.com/username/py-graph-match.git
$ cd py-graph-match
`

5. Add upstream as remote

`$ git remote add upstream https://github.com/nmdp-bioinformatics/py-graph-match`

6. Pull and merge latest changes from upstream master to your local master branch

`$ git checkout master`

7. make sure my fork (origin) master is up-to-date with upstream master

```
$ git pull upstream master
$ git pull upstream main
```

**(if you forget you will have merge conflicts)**

`$ git push `

(or more explicit)

`$ git push origin master`

8. Create a new local feature branch

`$ git checkout -b reorg-match`

9. Edit files locally

10. Commit changes to local feature branch
(get any updates that have occurred to upstream in the meantime)

```
$ git pull upstream master
$ git pull upstream main
$ git commit -m "made changes”
```

11. Push changes from local feature branch to remote feature branch on your fork

`$ git push origin reorg-match`

12. Browse to the Github web page for your fork repo (something like https://github.com/username-nmdp/py-graph-match) and hit the new pull request button

Edit the pull request description and hit save (or create or new, I can't remember) button

Other contributors will review the changes in the pull request

When the pull request looks good, it is merged into the upstream repo

Hit the delete branch button to delete your remote feature branch (the commits have been merge upstream, so it is no longer necessary)

13 Delete your local feature branch

`$ git branch -d new-feature-branch`