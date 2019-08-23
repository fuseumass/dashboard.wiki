# Step 1: Make a branch
Before you do any changes or even write any code, make sure to make a new branch to keep track of all your changes. This can be done using the git command `checkout` with a `-b` flag. In order to create a new branch and give it a meaningful name, you could write something like this in your cmd:

`git checkout -b ui_overhaul_in_mentorship_page`

This command will create a new branch called `ui_overhaul_in_mentorship_page`.

# Step 2: Make changes
Once you created a new branch go ahead and make all the changes you need, this is perhaps the easiest part of it all.

# Step 3: Push your new branch to github
After you make all your changes and commit then to you new branch. Upload this branch to GitHub by typing something like this on your cmd.

`git push -u origin ui_overhaul_in_mentorship_page`

This will upload your branch to our remote repository on github (and will make it possible for others to review your code)

# Step 4: Make a pull request
So after you upload your new branch to Github you have to make a pull request. A pull request is a way to say "hey here are all the changes I've made compared to the master branch". Pull request allow us to see the changes that have been made and merge them to the master branch.

Making a pull request is straightforward. 
## First
Go to the repository that you're pushing your code to. and click the "Compare and Pull Request Button". (See image below)

![](https://i.imgur.com/DXINb17.jpg)

## Then 
Write a description and title to the pull request and click on "Create Pull Request".(See image below)

![](https://i.imgur.com/UBqBSRR.jpg)

## Then Again 
Your pull request must be approved by another person (probably me). (See image below)

![](https://i.imgur.com/hZj44Jz.png)

## Finally
After I review your pull request, I'll merge your branch to the master branch and that's it.

![](https://i.imgur.com/bU547RB.png)
***

## In Summary
Nobody ever said collaboration was going to be easy. It sucks to have to do all these different steps to push code to github, but it helps us be accountable for our code and it helps us become better programmers. Also **FOLLOWING THIS METHOD IS MANDATORY!** you will no longer be able to just push to the master branch without supervision. As this project gets bigger and bigger we need to get more organized and this is one step closer to that.
