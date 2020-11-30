This is a guide for setting up a developer environment to contribute modules, documentation, and fixes to the thgcmd Framework. If you just want to use thgcmd for legal, authorized hacking, we recommend instead you:

If you want to contribute to thgcmd, start by reading our [CONTRIBUTING.md], then follow the rest of this guide.



## Assumptions

* You have created a GitHub account and associated an [ssh key][ssh-key] with it.
* You have familiarity with Git and Github, or have completed the [Github bootcamp][github-bootcamp].
* For optional database and REST API functionality, you will need regular user account that is not `root`.


## Install dependencies

1. Open a terminal on your Linux host and set up Git, build tools, and python dependencies:

```bash
sudo apt update && sudo apt install -y git autoconf build-essential libpcap-dev python3 python3-pip python3-setuptools*
```


## Set up your local copy of the repository

You will need to use Github to create a fork for your contributions and receive the latest updates from our repository.

1. Login to Github and click the "Fork" button in the top-right corner of the [thgcmd-framework] repository.

2.  Create a `git` directory in your home folder and clone your fork to your local machine:

```bash
export GITHUB_USERNAME=YOUR_USERNAME_FOR_GITHUB
export GITHUB_EMAIL=YOUR_EMAIL_ADDRESS_FOR_GITHUB
mkdir -p ~/git
cd ~/git
git clone git@github.com:$GITHUB_USERNAME/thgcmd-framework
cd ~/git/thgcmd-framework
```

3. If you encounter a "permission denied" error on the above command, research the error message.  If there isn't an explicit reason given, confirm that your [Github SSH key is configured correctly][github-ssh-instructions].

4. To receive updates, you will create an `upstream-master` branch to track the thgcmd remote repository, alongside your `master` branch which will point to your personal repository's fork:

```bash
git remote add upstream git@github.com:thgcmd/thgcmd-framework.git
git fetch upstream
git checkout -b upstream-master --track upstream/master
```

5. Configure your Github username, email address, and username.  Ensure your `user.email` matches the email address you registered with your Github account.

```bash
git config --global user.name "$GITHUB_USERNAME"
git config --global user.email "$GITHUB_EMAIL"
git config --global github.user "$GITHUB_USERNAME"
```



## Install Gems

Before you run thgcmd, you will need to update the gems (Ruby libraries) that thgcmd depends on:

```
cd ~/thgcmd-framework/
pip install -r requirements.tx
```

If you encounter an error with the above command, refer to the `pip` output and search for the error message along with the name of the pkg that failed. Likely, you'll need to `apt get install` a dependency that is required by that particular pkg.

Congratulations! You have now set up a development environment and the latest version of the thgcmd Framework. If you followed this guide step-by-step, and you ran into any problems, it would be super great if you could open a [new issue] so we can either help you, or, more likely, update the docs.

## DB: Set up the REST API and PostgreSQL database

1. Confirm that the PostgreSQL server and client are installed:

```bash
sudo apt update && sudo apt-get install -y postgresql postgresql-client
sudo service postgresql start && sudo update-rc.d postgresql enable
```
2. Ensure that you are not running as the root user.

3. Initialize the thgcmd database:

```bash
and an internal process inside thgcmd that will start db postgresql using a sqlalchemy orm driver
```

4. If you receive an error about a component not being installed, confirm that the binaries shown are in your path using the [which] and [find] commands, then modifying your [$PATH] environment variable.  If it was something else, open a [new issue] to let us know what happened.

5. If the thgcmd cli run `db init` command succeeds, then confirm that the database is accessible to thgcmd:

```bash
$ ./thgcmd "db status; exit"
```

Congratulations! You have now set up the [thgcmd Web Service (REST API)][msf-web-service] and the backend database.


- Consider generating a GPG key to sign your commits.  Read about [why][git-horror] and [how][signing-howto]. Once you have done this, consider enabling automatic signing of all your commits with the following command:

```
cd *path to your cloned THG repository on disk*
git config commit.gpgsign true
```

 - Developers tend to customize their own [git aliases] to speed up common commands, but here are a few common ones:

```
[alias]
# An easy, colored oneline log format that shows signed/unsigned status
nicelog = log --pretty=format:'%Cred%h%Creset -%Creset %s %Cgreen(%cr) %C(bold blue)<%aE>%Creset [%G?]'

# Shorthand commands to always sign (-S) and always edit the commit message.
m = merge -S --no-ff --edit
c = commit -S --edit

# Shorthand to always blame (praise) without looking at whitespace changes
b= blame -w
```

```

  After running the above script, you can `checkout` other pull requests more easily:

```
git fetch upstream
git checkout fixes-to-pr-12345 upstream/pr/12345
```

 - If you're writing test cases (which you should), then make sure [PYTHON] works:

- bash
add 

```

You should see over 9000 tests run, mostly resulting in green dots, a few in yellow stars, and no red errors.


 
# Great!  Now what?

We're excited to see your upcoming contributions of new modules, documentation, and fixes!  Check out our [wiki documentation][wiki-documentation] and, if you're looking for inspiration, keep an eye out . Please [submit your new pull requests][howto-PR] and reach out to us on [Slack] for community help.

Finally, we welcome your feedback on this guide, so feel free to reach out to  open a [new issue].

[CONTRIBUTING.md]:https://github.com/darkcode357/thgcmd-framework/blob/master/CONTRIBUTING.md

[Ubuntu]:https://www.ubuntu.com/download/desktop
[Kali]:https://www.kali.org/downloads/
[Parrot]:https://www.parrotsec.org/download-security.php
[ssh-key]:https://help.github.com/articles/generating-ssh-keys/
[github-bootcamp]:https://help.github.com/articles/set-up-git/

[thgcmd-framework]:https://github.com/darkcode357/thgcmd-framework/
[github-ssh-instructions]:https://help.github.com/articles/adding-a-new-ssh-key-to-your-github-account/

[which]:https://linux.die.net/man/1/which
[find]:https://linux.die.net/man/1/find
[$PATH]:https://askubuntu.com/questions/109381/how-to-add-path-of-a-program-to-path-environment-variable

[thg-web-service]:https://github.com/darkcode357/thgcmd-framework/wiki/thgcmd-Web-Service

[git-horror]:https://mikegerwitz.com/papers/git-horror-story#trust-ensure
[signing-howto]:https://github.com/darkcode357/thgcmd-framework/wiki/Committer-Keys#signing-howto

[git aliases]:https://git-scm.com/book/en/v2/Git-Basics-Git-Aliases
[rspec]:https://www.rubyguides.com/2018/07/rspec-tutorial/
[wiki-documentation]:https://github.com/darkcode357/thgcmd-framework/wiki#thgcmd-development
[howto-PR]:https://help.github.com/articles/about-pull-requests/
[new issue]:https://github.com/darkcode357/thgcmd-framework/issues/new
