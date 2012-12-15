## Guidelines

* If you see a problem on the wiki and you know what it should say, please just go ahead and fix it. 
* If you see a bug in the code (or the running app), check the github issue list and comment on the issue if there is one.  If you know how to fix it, go for it! (see below) If you don't know how to fix it, please create a new issue.
* If you want to help with the code...
  * Fork the repo (click the fork button in the upper-right and you will get a copy of the git repo at github.com/you/bridge_troll which you can clone and work with locally)
  * `rake spec` : these should pass before you begin work. If it doesn't pass, it means one of two things: either there's a problem with the code, or you've got something unique going on with your environment. So find out if the tests are passing for everybody else.
  * Add a note to the [story](https://www.pivotaltracker.com/projects/608983/) you plan to work on 
  * Write a test (an RSpec example)
  * Make it pass
  * Submit a pull request, if you are fixing an existing issue, include a comment like "this commit fixes #116" to associate the issue to the pull request (push to your fork and click the pull request button in the upper-right)


