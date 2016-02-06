# Git and GitHub Information

Note that Git is separate from GitHub. 
GitHub is a service in which we can use Git to push to remote hosts.

## Git Information

The following are some definitions that will help you speak the 'Git' language:
* **Repository** - A repository is essentially a codebase surrounding a project or group of projects.
* **Cloning** - Idea here is to take a copy of a repository and place it locally and allow you to develop on it.
* **Branch** - Consider a tree. As it grows, branches stem from the base of the tree and develop independently. A branch in a Git repository is very similar to this. It is like duplicating the current state of a project to work on a certain feature, without interfering with other people’s progress on a different part of the project.
* **Merge** - Consider a tree again, only this time it’s branches are deformed and warp back into the base of the tree itself. This is a merge. Once you have completed work on a feature in a branch of the repository, it can be merged into the main code base, referred to as the master branch.
* **Commit** - A commit is like a snapshot of your project at one point in time. It is (in a literal sense) committing to the work you’ve done. After you’ve done some coding, it is a way to save all of your changes locally to the repository.
* **Push** - If your repository has remote references (that is, a repository that is not just local, like something on GitHub) once you have committed your changes, they have been saved but will not be seen in the remote repository until they have been pushed there.
* **Pull** - Similar to a push, but in the opposite direction. If someone has made changes to the repository and you want them to appear on your local version, you will need to pull them from the remote version.
* **Git Ignore** - File which specifies which things to NOT upload to the repository. Useful for us, because we can ignore large files that we never change and exist in the repository.
* **Reverts** - Allows you to go back in time to previous commits. Also will allow us to fix broken things hopefully.
* **Merge Conflicts** - Please refer to the merge conflict section.
* **Git Work Flow** - Practice for how to manage a particular repository. For ours, please refer to our guide.

# Merge Conflicts
Oh no! When I try to merge my two branches it says there’s a merge conflict! What do I do?! Where do I go?! Who do I blame?! First of all, there’s not necessarily anyone to blame. As for what to do and where to go, that depends!
Let’s say you’re working on your branch and finally finish everything you set out to do. You tested everything, it works, it’s beautiful and you open a pull request into master. Depending on if there are conflicts or not you will able to merge right away, but we care about what to do if there is a conflict. First of all, a conflict only occurs if there exists changes which are unambiguous. This means it isn’t just an addition of some code or the like. Inside of your file where the conflict is found the following will be placed:

    <<<<<<< HEAD
        My work
    =======
        Other branch work stuff
    >>>>>>> walrusBranch

This is Git’s way of directly showing you where the conflicts are. From here there are generally four things you can do depending on your Git client.

* Resolve using “mine”.
* Resolve using “theirs”.
* Manually edit and piece together the code via working with the above Git plaintext stuff.
* Use an external Git resolution client.

The first two options are fairly self-explanatory. These are just signals to Git to just take either your branch or the others “conflict section”. Manually editing would be achieved through opening up the file where the conflict exists in something like Notepad++ and editing from there. This is where you can take the conflict section from both branches and piece together what you need to make it work. Lastly, any Git conflict resolution tool can make this all easy, but that’s up to you to explore.

In terms of the project - Tyler will always take care of the merge conflicts.

# GitHub Information
GitHub is just a remote host for repositories. The nice thing is that it gives us a lot of online neat features. These will mostly be managed through Tyler - if you would like more information, shoot me an email.

# Source Tree
This will be the software that the project will be supporting.
There do indeed exist options for Linux based distributions - if you need them: send Tyler an email.

Source Tree will allow you to visualize the tree that is the project as well as easily control what files are to be committed. Another good feature is that the program will remind you to enter commit messages. Lots more exists, but lucky for us it is very easy to use, and through good interface design does not require any explanation.