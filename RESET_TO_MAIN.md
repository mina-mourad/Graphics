# Make your folder exactly the same as main (PowerShell)

Use this when your local code is messed up and you only want what is on `main` on GitHub.

**Warning: this deletes every change you made on your computer (edited files and new files). It cannot be undone.**
If you want to keep anything, copy the whole project folder somewhere else first.

Open a terminal in the project folder (the one that contains `CMakeLists.txt`) and run the commands one by one:

```
git fetch origin
git checkout -f main
git reset --hard origin/main
git clean -fd
```

Check that it worked:

```
git status
```

It should say `nothing to commit, working tree clean`.

What each command does:

1. `git fetch origin` downloads the latest from GitHub.
2. `git checkout -f main` switches to `main`, even if you have changes in the way.
3. `git reset --hard origin/main` makes all files exactly the same as `main`.
4. `git clean -fd` deletes new files and folders that Git does not know about.

None of these commands push anything to GitHub.
