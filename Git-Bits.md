### Top 5 Commands

1. `git status`
    - Shows the current status of your git repository, including:
        - What files you've edited (shown in red until you `git add` them)
        - What you've deleted (shown in red until you `git add` them)
        - What things are ready to be committed (shown in green)
        - Whether you have any conflicts (shown in a different color)
        - Whether your code has been pushed to your fork ("Your branch is up-to-date...")
1. `git add <file1> <file2>`
    - Adds ("stages") a file to the index, which is where `git commit` pulls changes from
    - You can just use `git add src` to add every change you've made inside the `src` folder.
        - Please make sure you actually intend to commit EVERYTHING you change inside that folder before you run this.
1. `git commit`
    - Takes the changes staged by `git add` and records them as a new commit
    - When you run this, it opens the `vi` editor by default, so you can write a message for your commit. See the readme for instructions on using `vi`
    - You can also use `git commit -m "your message in quotes here"` to write the message directly
1. `git pull`
    - Pulls down commits from the specified remote
    - Most often used like `git pull upstream master` -- this means "pull the `master` branch from the `upstream` remote
    - You need (well, you should) do this both daily and before using `git push`, to ensure your changes don't cause conflicts
1. `git push`
    - Pushes your commits to a remote
    - Most often used like `git push origin master` -- "push the `master` branch to `origin`"
    - Do this after you make a couple commits


### Initial Setup

After you use Eclipse to clone this repository, like the [README](https://github.com/Spartronics4915/2016-Stronghold/blob/master/README.md) describes, you may need to do several additional things.

1. In Eclipse, right click on the project in the project browser on the left. Go to `Show In` -> `System Explorer`
1. Right click on the folder in Explorer and go to `Git Bash Here` or the equivalent.
1. Run this command to set up the `upstream` "remote". This is the official place your code will end up in. `git remote add upstream https://github.com/Spartronics4915/2016-Stronghold.git`

Now you'll have an `upstream` remote which you need to pull from before you start writing more code, to ensure you're basing your things off the latest changes.

The flow goes upstream -> your computer -> origin -> pull request to upstream
