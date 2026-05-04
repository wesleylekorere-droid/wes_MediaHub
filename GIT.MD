### WHEN A PROJECT IS NEW
On github .com - create a repository
a. Provide repository name
b. Set the privacy
c. Get your url on creation

start git process from project terminal 
1. initializing the git folder: git init
2. Connect local project to repo url:git remote add origin <url>
3. Initialial adding of files: git add .
4. make commit : git commit -m "worked on"
5. ensure you have a password token to allow push 
6. push using token via this command
git push origin master
where master is referencing the default branch where work will be saved
https://github.com/wesleylekorere-droid/wes_MediaHub.git
https://github.com/wesleylekorere-droid/wes_MediaHub.git

### INCASE THE PUSH DOESNT WORK BASED OF PERMISSION
 -gh auth logout
 -gh auth login 
   -requires your personal token

after login proceed to do push 

### to get project on a new device
- select project saving location - open terminal here
- git clone linktorepo

### update project
-git add .
-git commit -m "commit msg here"
-git push -u origin master/main

### TO REMOVE ITEMS ALREADY PUSHED B4 .GITIGNORE
- git rm --cached .env
- git commit -m"add message"
- git push origin master