OMG! It is so awesome that you are reading this.  We need all sorts of help and we're still learning how to effectively run an open source project.  If something seems strange, don't assume that things are the way they are because we want it that way, maybe it was the right thing at the time and it isn't anymore, maybe it's not quite done, maybe we made a mistake... consider it an invitation.  

## Guidelines

* If you see a problem on the wiki and you know what it should say, please just go ahead and fix it. 
* If you see a problem in the code (or the running app), check the github issue list and comment on the issue if there is one.  If you know how to fix it, go for it! (see below) If you don't know how to fix it, please create a new issue.
* If you want to help with the code...
  * Fork the repo (click the fork button in the upper-right and you will get a copy of the git repo at github.com/you/bridge_troll which you can clone and work with locally)
  * `rake spec` : these should pass before you begin work. If it doesn't pass, it means one of two things: either there's a problem with the code, or you've got something unique going on with your environment. So find out if the tests are passing for everybody else.
  * Add a note to the [issue](https://github.com/railsbridge/bridge_troll/issues) you plan to work on -- creating the issue in advance is optional, since github will auto-create an issue for you when you make a pull request
  * Write a test (an RSpec example)
  * Make it pass
  * Submit a pull request, if you are fixing an existing issue, include a comment like "this commit fixes #116" to associate the issue to the pull request (push to your fork and click the pull request button in the upper-right)



