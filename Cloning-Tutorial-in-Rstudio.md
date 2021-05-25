# Intro
In this tutorial we will go over how to `clone` a repository using Rstudio UI and GitHub. 

## Prereqs
For this tutorial you will need to have an SSH key set up on your GitHub account. If you are cloning a repository that is private, you need to be added as a contributor on the repository before cloning.
***

# GitHub
The first step to cloning on GitHub is obtaining the repository URL. Navigate to the repository main page and click on the green `Code` drop-down menu. Select `SSH` as your cloning method, and you should be able to copy a URL that starts with `git@github.com`. Copy this URL and you're all set on the GitHub side of things. 

# Rstudio
Open a new instance of Rstudio, and navigate into a directory where you would like to clone the repository. After navigating to the directory, enter the `New Project Wizard`. The wizard will prompt you to choose one of three options, click `Version Control`, and on the next page select `Git`. The wizard will now prompt you for a `Repository URL`, paste the URL you copied from GitHub here. Ensure the subdirectory is correct in the last box and hit `Create Project`. After successfully cloning Rstudio will now reload, and you're all set.