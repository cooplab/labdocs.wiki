## "Gitting" Setup

To collaborate with Git through Github, you'll need to get setup with SSH public keys. Github has excellent documentation on [how to setup your SSH public keys](https://help.github.com/articles/generating-an-ssh-key/). Remember: **do not share your private key!**

## Collaborating with Git

Github has some basic information on using Git [here](https://guides.github.com/activities/hello-world/).

## .gitignore files for R, Python, C and LaTeX

If you collaborate on a project, chances are programming languages, your OS, and LaTeX may create files that should *not* be checked into a Git repo. You can ignore specific files or file patterns with a `.gitignore` file, which can be local to your project or global across your user account. Fortunately, Github has a collection of useful `.gitignore` templates: https://github.com/github/gitignore.

- [TeX](https://github.com/github/gitignore/blob/master/TeX.gitignore)
- [R](https://github.com/github/gitignore/blob/master/R.gitignore)
- [Python](https://github.com/github/gitignore/blob/master/Python.gitignore)
- [OS X](https://github.com/github/gitignore/blob/master/Global/OSX.gitignore)
- [Vim](https://github.com/github/gitignore/blob/master/Global/Vim.gitignore)

You can use `curl` to download these, e.g.

    $ curl https://github.com/github/gitignore/blob/master/TeX.gitignore > ~/.gitignore
    $ curl https://github.com/github/gitignore/blob/master/R.gitignore >> ~/.gitignore
    $ # note >> above!
