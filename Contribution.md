# Contribution
## Introduction

It is assumed that you know a little about node.js and git. Otherwise, [here's some help to get started with git](https://help.github.com/en/github/using-git) and [here’s some help to get started with node.js.](https://nodejs.org/en/docs/guides/getting-started-guide/)

* Install [Node.js](https://nodejs.org/)
* Install [Git](https://git-scm.com/)
* [Fork](https://help.github.com/en/github/getting-started-with-github/fork-a-repo) AstraSolaris
* Open your OS’s terminal
* Change into the directory you’d like
* Clone your forked repo

      git clone https://github.com/[yourgithubname]/AstraSolaris.git

* Go into the AstraSolaris directory.
        
      cd ./AstraSolaris

* Install the dependencies

      npm install

## Next Steps

As per the npm standard, ‘start’ is the place to begin the package.

    npm start

This script will start a local server similar to [astrasolaris.org](https://astrasolaris.org/), but instead will be hosted on your local machine. Go to http://localhost:8000/ in your Browser to check it out.



## Making changes

When you’ve decided to make changes, start with the following:

* Update your local repository
        
      git pull https://github.com/SEscobedo/AstraSolaris.git
      git push

* Make a new branch from the dev branch
        
      git checkout dev
      git branch [myNewBranch]
      git checkout [myNewBranch]

* Add your changes to your commit.
* Push the changes to your forked repository.
* Open a Pull Request (PR)


This project is currently contributed to mostly via everyone's spare time. Please keep that in mind as it may take some time for the appropriate feedback to get to you.