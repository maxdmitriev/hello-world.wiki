```

git init
git config user.name "Max Dmitriev";
git config user.email "max.dmitriev@example.com";
git config user.name; git config user.email
git remote add origin https://github.com/maxdmitriev/hello-world.git
git remote -v
git fetch
git checkout master

git status
git add .
git status
git commit -m "First commit"
git push -u origin master
    OR
git push -u origin my_other_branch


SEE LOCAL BRANCHES
git branch

SWITCH INTO ANOTHER LOCAL BRANCH
git checkout my_other_branch


SEE REMOTE BRANCHES
git branch -avv


CHECKOUT REMOTE BRANCH
git fetch
git checkout -b my_remote_branch

RESOLVE MERGING ISSUE
git merge --abort

"Please enter the commit message for your changes. Lines starting
# with '#' will be ignored, and an empty message aborts the commit."

press "i"
write your merge message
press "esc"
write ":wq"
then press enter

REMOVE BRANCH LOCALY ONLY
git branch -d my_branch
    OR ("-D" mean force)
git branch -D my_branch



git pull origin master

```