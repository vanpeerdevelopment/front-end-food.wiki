[Git](https://git-scm.com/) is the version control system I use for the front end food project. The reference documentation can be found [here](https://git-scm.com/) or by using `man git` on the command line. Another interesting source of information about git is the book Pro Git by Scott Chacon and Ben Straub. It is freely available on the [git website](https://git-scm.com/book/en/v2).

## Installation
Installing git on Ubuntu is very simple. Just execute `sudo apt-get install git` and you're ready to get going.

## Initialization
* Username  
`git config --global user.name "vanpeerdevelopment"`
* Email address  
`git config --global user.email "dieter@vanpeerdevelopment.be"`
* Default push strategy, if this strategy is not set git will give a warning every time you push that the default value is going to change in a newer version. Setting the strategy to simple will push the current branch to its upstream branch if they have the same name.  
`git config --global push.default simple`
