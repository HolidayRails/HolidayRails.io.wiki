[Forking](https://help.github.com/articles/fork-a-repo/)  

First fork the repo onto your Github account  
Then get the clone URL of your fork (right sidebar of your fork's page)  
Use this URL to clone the fork to you computer in your terminal  
     `$ git clone URL`  
(The URL will look something like https://github.com/username/forkname.git)

Now, sync the cloned fork to work with the original repo  
First in your terminal, make sure you're in the right directory  
     `$ git remote -v `  
You should see two lines:  
     origin URL OF YOUR FORK (fetch)  
     origin URL OF YOUR FORK (push)  

Go back to the original repo on Github and get that URL for the last step  
     `$ git remote add upstream URL OF THE ORIGINIAL REPO `  

Check to make sure it worked  
     `$ git remote -v `  
You should now see four lines instead of two:  
     origin URL OF YOUR FORK (fetch)  
     origin URL OF YOUR FORK (push)  
     upstream URL OF ORIGINAL REPO (fetch)   
     upstream URL OF ORIGINAL REPO (push)   

YAY!