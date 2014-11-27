EasyCukes comes with a set of predefined steps you can use for interacting with SCMs. It may be useful in some contexts to be able manipulating SCMs directly during your tests. You can use them without any additional development, and/or implement your own steps in addition to those we provide:

#Git interactions
##Cloning a Git repository
__Syntax__: `the git repository located in \"([^\"]*)\" is cloned into \"([^\"]*)\"`

__Example__: `the git repository located in "https://github.com/user/repo.git" is cloned into "c:/tmp/"`

It'll simply clone the specified git repository to the specified location. We're internally relying on _jGit_ to do so.

##Committing and pushing in a Git repository
__Syntax__: `I commit and push the Git repository located in \"([^\"]*)\" with the message \"([^\"]*)\"`

__Example__: `I commit and push the Git repository located in "c:/tmp/" with the message "commit message"`

It'll allow to commit all files in the repository, and finally push the repository to the remote one which has been previously cloned.

#Mercurial interactions
##Cloning a Mercurial repository
__Syntax__: `the mercurial repository located in \"([^\"]*)\" is cloned into \"([^\"]*)\"`

__Example__: `the mercurial repository located in "https://some/url/hgrepo" is cloned into "c:/tmp/"`

It'll simply clone the specified hg repository to the specified location. We're internally relying on _hg4j_ to do so.

##Committing and pushing in a Mercurial repository
__Syntax__: `I commit and push the Mercurial repository located in \"([^\"]*)\" to \"([^\"]*)\" with the message \"([^\"]*)\"`

__Example__: `I commit and push the Mercurial repository located in "c:/tmp/" to "https://some/url/hgrepo" with the message "commit message"`

It'll allow to commit all files in the repository, and finally push the repository to the remote one which has been previously cloned.

#SVN interactions
##Checking out a SVN repository
__Syntax__: `the svn repository located in \"([^\"]*)\" is checked out into \"([^\"]*)\"`

__Example__: `the svn repository located in "http://some/url/svnrepo" is checked out into "c:/tmp/"`

It'll simply checkout the specified svn repository to the specified location. We're internally relying on _svnkit_ to do so.

##Committing on a SVN repository
__Syntax__: `I commit the SVN repository located in \"([^\"]*)\" with the message \"([^\"]*)\"`

__Example__: `I commit the SVN repository located in "c:/tmp/" with the message "commit message"`

It'll simply perform a commit of the specified repository with a particular commit message.