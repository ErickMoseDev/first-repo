# This is a demo repo

Class demo on how to create a repository and push it to github  
The steps are as follows:

-   `git init`
-   `git add .`
-   `git commit -m "initial commit"`

Go to your github and add a new repository  
Get the ssh for connecting your online repo with your local repo and add it like as follows:

-   `git remote add origin <your repo ssh>`
-   `git branch -M main`
-   `git push -u origin main`

This should push your local changes to your online repo  
For subsequent pushes, we only need to use the following:

-   `git push`
