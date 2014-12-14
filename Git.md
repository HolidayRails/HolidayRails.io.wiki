[Forking](https://help.github.com/articles/fork-a-repo/)  

First fork the repo on your Github account  
Then get the clone URL of your fork (right sidebar of your fork's page) 
Use the URL to clone the fork to you computer in your terminal ($ git clone URL)  

Now, sync the cloned fork to work with the original repo 
First go back to the original repo on Github and get that URL 
Now, in your terminal, make sure you're in the right directory
     $ git remote -v  
You should see two lines:  
     origin URL OF YOUR FORK (fetch)  
     origin URL OF YOUR FORK (push)
Now connect these to the "upstream," orginal repo
     $ git remote add upstream URL OF THE ORIGINIAL REPO
Check to make sure it worked  
     $ git remote -v  
You should now see four lines instead of two:  
     origin URL OF YOUR FORK (fetch)  
     origin URL OF YOUR FORK (push)  
     upstream URL OF ORIGINAL REPO (fetch)  
     upstream URL OF ORIGINAL REPO (push)  

