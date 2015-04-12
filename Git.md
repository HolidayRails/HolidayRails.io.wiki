[Slide deck from GDI intro to Git and Github](https://girldevelopit.github.io/gdi-core-git-github/#/)  

[Using Git Responsibly](http://tutorials.jumpstartlab.com/academy/workshops/using_git_responsibly.html)

[Atlassian tutorials](https://www.atlassian.com/git/tutorials/setting-up-a-repository)   

[Basic Branching and Merging](http://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) (Notes forthcoming...)  

  
[Forking other people's projects](https://help.github.com/articles/fork-a-repo/)  
First fork the project's repo by clicking on the fork option on the project page.  
Now go to your own Github page, find the fork, and open up its page.    
Get the clone URL of the fork from the right sidebar of your fork's page.  
Use this URL to clone the fork onto your computer in your terminal:  

``$ git clone URL``  
(The URL will look something like https://github.com/username/forkname.git)

Now, sync the cloned fork to work with the original repo  
First in your terminal, make sure you're in the right directory:  

``$ git remote -v`` 

You should see two lines:  

     origin URL OF YOUR FORK (fetch)  
     origin URL OF YOUR FORK (push)  

Go back to the original project repo on Github (NOT your fork--the ORIGINAL).  
Get the URL from the original repo and use this URL for the last step:  

`$ git remote add upstream URL OF THE ORIGINIAL REPO `  

Check to make sure it worked:  

`$ git remote -v `  

You should now see four lines instead of two:  

     origin URL OF YOUR FORK (fetch)  
     origin URL OF YOUR FORK (push)  
     upstream URL OF ORIGINAL REPO (fetch)   
     upstream URL OF ORIGINAL REPO (push)   

YAY!  


  
More git stuff...  

`$ git status` to check stuff

There are at least three forms of the git add command:  
`$ git add foo.txt` adds a file named foo.txt  
`$ git add . `adds all new files and changed files, except deleted files  
`$ git add -A `adds everything, including deletions  

Here are two forms of commit  
`$ git commit -m 'add message here' `  
`$ git commit -a` stages and commits all files tracked, modified  

Two different ways to reboot your local git repo:  
`$ git reset --hard HEAD` takes you back to your most recent local commit.  
To discard all local changes and reset back to the main repo,  
first `$ git fetch origin` and then `$ git reset --hard origin/master`  

Two ways to view project history  
`$ git log`  
`$ git log --oneline`  