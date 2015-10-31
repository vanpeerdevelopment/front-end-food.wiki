[Git](https://git-scm.com/) is the version control system I use for the front end food project. The reference documentation can be found [here](https://git-scm.com/) or by using `man git` on the command line. Another interesting source of information is the book Pro Git by Scott Chacon and Ben Straub. It is freely available on the [git website](https://git-scm.com/book/en/v2).

## Installation
Installing git on Ubuntu is very simple. Just execute `sudo apt-get install git` and you're ready to get going.

## Git Branch in Command Prompt
By adding the git branch in the command prompt you'll always immediatly know which branch you're working on. The bash script doing this can be found [here](https://github.com/git/git/blob/master/contrib/completion/git-prompt.sh).

1. Download the script  
`curl https://raw.githubusercontent.com/git/git/master/contrib/completion/git-prompt.sh -o ~/.git-prompt.sh`
2. Load it when you start a terminal and define how to show the branch information by adapting your `.bashrc`  
`source ~/.git-prompt.sh`  
`PROMPT_COMMAND='__git_ps1 "\u@\h:\w" "\\\$ "'`

## General Configuration
* Username  
`git config --global user.name "vanpeerdevelopment"`
* Email address  
`git config --global user.email "dieter@vanpeerdevelopment.be"`
* Default push strategy: if this strategy is not configured git will give a warning every time you push. Git will tell you that the default push strategy is going to change in a newer version. Setting the strategy to simple will only push the current branch to its upstream branch if they have the same name.  
`git config --global push.default simple`
*  Do a rebase when pulling by default, this will give a [cleaner commit history](http://gitready.com/advanced/2009/02/11/pull-with-rebase.html)  
`git config --global pull.rebase true`

## Credentials
Entering your credentials every time you want to push some changes is a bit cumbersome. There are [several solutions](http://blog.iqandreas.com/git/storing-https-authentication-in-ubuntu-and-arch-linux/) to avoid this.

1. Caching your credentials. By default your credentials will be cached for 900 seconds, but you can also configure this duration.  
`git config --global credential.helper cache`  
`git config --global credential.helper 'cache --timeout=300'`  
Clearing this cache before the timeout is also possible  
`git credential-cache exit`
2. Storing your credentials. You can store your credentials on disk, they are however stored unencrypted so it's important to set the file permissions correctly to secure it.  
`git config --global credential.helper store`
3. Storing credentials using `gnome-keyring`. This way your credentials will be stored more securely.   
`sudo apt-get install libgnome-keyring-dev`  
`sudo make --directory=/usr/share/doc/git/contrib/credential/gnome-keyring`  
`git config --global credential.helper /usr/share/doc/git/contrib/credential/gnome-keyring/git-credential-gnome-keyring`
4. Instead of connecting with GitHub over `https` it is also possible to connect using `ssh`. This way you can use generated public and private keypairs to authenticate instead of user name password combinations. How to generate keys and use them with GitHub can be found [here](https://help.github.com/articles/generating-ssh-keys/). Don't forget to [update your repositories remote urls](https://help.github.com/articles/changing-a-remote-s-url/) to use ssh.

## [.gitignore](http://git-scm.com/docs/gitignore)
In the .gitignore file at the root of your project you can configure which files and directories you do not want to commit. Typically you don't commit files that are automatically generated. The .gitignore file is committed into the git repository in order to share these settings with all contributors. Sometimes you have some generated files you don't want to commit that you don't expect other contributors will have, such as editor specific files. You can ignore them by adding them to the file `.git/info/exclude` in your project. These rules will be checked but not committed.

If you have added a file or directory you want to ignore but already committed it previously, git will not ignore this file or directory. You must untrack the file or directory first with the command `git rm --cached`.

More information about the patterns to use in the .gitignore file can be found in the [git documentation](http://git-scm.com/docs/gitignore). If you need some inspiration you can also take a look at this [list of commonly used .gitignore settings](https://github.com/github/gitignore) or at [these generic ignore settings](https://gist.github.com/octocat/9257657).

## Create an Empty Orphan Branch
If you want to create a `gh-pages` branch on GitHub you want to create an empty branch which is not related to the master branch. This is called an orphan branch. 

	git clone https://github.com/username/repo.git
	
	cd repo
	git checkout --orphan branch_name
	git rm -rf .
	
	touch temp
	git add -A
	git commit -m "Create branch_name"
	rm temp
	git add -A
	git commit -m "Create empty branch_name"
	
	git push origin branch_name

Creating and committing the temporary file and removing it again is necessary. Otherwise git is confused the new branch is empty and won't let you push.

## Tips
### Commit Messages
Commit messages can be very useful to quickly find out what recently changed in a project or to get an idea which commit to inspect a little more closely to check out some recent changes. That's why it is very important to have concise, precise and uniform commit messages. Chris Beams describes in his post [the seven rules of a great commit message](http://chris.beams.io/posts/git-commit/) seven guidelines which can help you to write better commit messages. A good commit message should be able to complete the following sentence: if applied, this commit will ...

1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain what and why vs. how
