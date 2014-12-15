
check versions of things  
`$ ruby -v`
`$ rails -v`
`$ rvm list`
`$ rvm gemset list`  

toggle between gemsets  
`$ rvm gemset use global`
`$ rvm gemset use default`
`$ rvm gemset use learn-rails`  

include hidden files in list:  
`$ ls -1pa`  

Git stuff...  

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

