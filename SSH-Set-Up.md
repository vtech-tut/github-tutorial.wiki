# Intro
Recently GitHub has been moving away from traditional login practices as they are insecure. GitHub will stop supporting traditional authentication on Aug. 13th 2021, and now recommends we use SSH Key or 2-factor authentication. Below are steps to setting up SSH authentication for both Windows and Mac OS, a more complete resource can be found here: https://docs.github.com/en/github/authenticating-to-github/connecting-to-github-with-ssh
***

# SSH Key Generation
Everything will take place inside of the `git bash` terminal, there are other ways to do this, but this is the easiest.
Enter the following in the terminal keeping the quotes but replacing the email with your GitHub email:
`ssh-keygen -t ed25519 -C "your_email@example.com"`
You will now see a line that say something similar to this (on some machine it will look slightly different): `> Enter a file in which to save the key (/home/you/.ssh/id_ed25519): [Press enter]`
Press enter, this will save the newly generated key in a global location on your machine, less headache later.

# Setting a global username
Use this command: `git config --global user.name "Mona Lisa"`
