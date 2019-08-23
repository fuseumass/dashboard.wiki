If you're reading this we are assuming that you are an organizer trying to customize dashboard to suit your individual needs. The instructions on this page assume that you've already completed the steps on the [Getting Started](https://github.com/hackumass/dashboard/wiki/Getting-Started) page.

## Editing the hackathon config
At this point you'll probably want to edit the hackathon config to suit your needs. We won't go over the documentation for each option here (you can check the other pages for that). But we will go over a few steps you'll need to follow in order to make changes to this submodule git repository.

1. First navigate in your terminal to the `hackathon-config` folder.
2. Next please run `git checkout master`
3. Make all the edits you desire in the `hackathon-config` folder (you can preview these at the site running at [http://localhost:3000](http://localhost:3000) by simply refreshing the page)
    - Note: You may have to make some additional accounts that are attendees or mentors in order to be able to visit all of the pages.
4. From within your `hackathon-config` folder, add your changes to be tracked by git with `git add .` and then run `git commit -am "Your commit message here"` to commit your changes.
    - Before you do this it's really important that you make sure you've checked out the `master` branch and that your git repo is not in a `detatched-head` state. You can check this by running `git status`.
5. Finally run `git push origin master`

At this point if you ever find that your submodules are messed up in any way. You can always just delete your local dashboard repository and run through the steps in [getting started](https://github.com/hackumass/dashboard/wiki/Getting-Started#[Users]-Downloading-the-dashboard-repo) again. Since your changes to the configuration repo are already pushed to the remote, you won't lose them.

Remember that you're never comitting anything to your local dashboard repo. Only to the submodule that you've forked. It's okay to have untracked changes in the dashboard repo. As long as you've committed & pushed everything in the submodule, you will be in perfect shape!

## In the case of updates
In the case of updates to the main dashbaord repo. You can pull them into your local copy by simply running `git stash && git pull origin master && git stash pop` from within your local dashboard folder. This method will _never_ have any conflicts because you should never be committing anything to the dashboard repo. Enjoy seamless updates that you can integrate as soon as we release them :)

In the case of updates to dashboard that also require updates to the config repo (we'll try to avoid this as much as possible!). We will communicate this change in the release notes and you will have to deal with a merge conflict. Simply keep as much of your copy as you can while also integrating the changes we've made.

In this situation you'll have to do the following from within your `hackathon-config` folder.
1. `git add remote upstream https://github.com/hackumass/redpandahacks-config.git`
2. `git pull upstream master`
3. Deal with the merge conflicts! Keep your content and our formatting and you should be good to go :)
