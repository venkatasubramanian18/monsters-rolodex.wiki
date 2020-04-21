This is how promoted to GITHUB
* git remote set-url origin https://github.com/venkatasubramanian18/monsters-rolodex.git
* yarn deploy
  For yarn deploy added homepage, predeploy and deploy in package.json
    "homepage": "https://venkatasubramanian18.github.io/monsters-rolodex",
    "predeploy": "yarn build",
    "deploy": "gh-pages -d build"
* Sometimes it might fail due to email error for that we can use
  git config --global user.email "youremail@gmail.com" 

To push the code to GIT
* git add -A
* git commit -m "adding file for github pages"
