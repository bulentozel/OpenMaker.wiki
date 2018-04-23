# GIT Tips

## A. Resolving Conflicts

### 0. General Rule To Avoid Conflicts:

Before making any changes locally get the updates from upstream (the trunk at the github). Use the following command to do so:

***
    $ git pull
***

### 1. Non Conflicting Changes At Upstream

It is possible that you are in the middle of something, and you learn that there are upstream changes that are possibly relevant to what you are doing. So when your local changes ***do not conflict*** with the changes in the upstream, the 'git pull' will let you get the changes and you can move forward:

***
    $ git pull
    $ git commit name-of-the-file -m "Comments about your change"
    $ git push 
***

Note that if you have made changes to more than one file, repeat the 'commit-push' steps for each file.
 
### 2. Non-overlapping Changes At the Upstream

It is possible that you are in the middle of something, and you learn that there are upstream changes that are possibly relevant to what you are doing. So when your local changes and the changes in the upstream are in the same file, then the 'git pull' will give following warning:

***
    $ git pull
    error: Your local changes to the following files would be over ConsGoods/Firm_Producer_Functions.c
    Please, commit your changes or stash them before you can merge
***
This means that (1) You have made changes but you haven't pushed, (2) Some of the changes you have made are in the same file as someone's else recent change (3) You don't have a conflict with that change at the upstream. A conflict here means that your changes and changes that are at the upstream are in different parts of the file, in other words, they don't have any overlapping lines. Here is the solution:

***
    $ git stash  
    $ git pull  
    $ git stash pop 
***

Now you can commit and push your changes with the following usual cycle:

***
    $ git commit name-of-the-file -m "Comments about your change"
    $ git push  
***

###### 3. A Real Conflict

If you have a conflict, that is if the changes you have made and the change is done by someone else do have overlapping lines, you will get following warning while stashing back your changes.

***
    $ git stash pop 
    Auto-merging scraper.py
    CONFLICT (content): Scraping/scraper.py
***

This means that the GIT merged the conflicting parts in the file "Scraping/scraper.py". However, the good news is that it marks it properly so you can inspect it and correct it. The conflicting parts are automatically annotated as follows:

****
    <<<<<<< Updated upstream
    // - A change at upstream
    =======
    // - A change at local
    >>>>>>> Stashed changes
****

The arrows indicate the beginning (<<<<) and the end (>>>>) of a conflicting part.
The part above "===" line is the change at the upstream. The part below it is your local change.

Then it is your responsibility to decide what to keep and communicate it with your collaborators. So edit the file clearing annotations and submit back your changes.
 
Note that there may be more than such files or parts in the same file.

### 4. Too Many Conflicts to To Deal One By One
If there are too many conflicts and you don't want to inspect each one of them. And if you are sure whatever you have changed including new files and folders that are not tracked by Git are discardable. So you want to overwrite whatever you have, then use this at your own risk:

Just in case, I suggest you make a copy of your local changes some other locations other than the current folder. *You will lose all the changes including untracked files with the following solution*.

***
    git fetch origin master
    git reset --hard FETCH_HEAD
    git clean -df
***

If instead, you want to decide which one of the untracked files you want to keep, in an interactive manner, instead of *f* use *i* option at the cleanup stage. This will let you decide what you want to keep.

***
    git fetch origin master
    git reset --hard FETCH_HEAD
    git clean -di
***

### 5. Reverting modifications before a pull request. 
If all the modifications that are done locally are ignorable and you want to update your local version and you don't want to deal with the conflict management. 

***
    git reset --hard
***


## B. Password Updates

When password is updated use the following commans to be prompted for the new password
```
$git config --global credential.helper osxkeychain
``` 
Bulent Ozel