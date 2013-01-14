# Bridge Troll


[![Build Status](https://secure.travis-ci.org/railsbridge/bridge_troll.png)](http://travis-ci.org/railsbridge/bridge_troll)


This is a Rails app that helps RailsBridge workshop organizers plan their events. We also use it as a teaching tool and an open-source community testbed.


## Want to help out?

Please join the [google group](https://groups.google.com/forum/?fromgroups#!forum/bridge-troll) and send a quick note introducing yourself.



#### Overview:
* Get the repo running locally (via a fork)
* Check out the issues on Pivotal Tracker
* Write some pretty code
* Merge with upstream, push to your remote (fork), then submit a pull request
* Pat yourself on the back!


###Detailed Setup:
* If you haven’t attended a RailsBridge workshop or otherwise installed Rails and all the related bits, refer to [Railsbridge Installfest](http://installfest.railsbridge.org/installfest/get_a_sticker) to verify that you have all the correct tools installed.  
* Fork this repo (see fork button in top right [here](https://github.com/railsbridge/bridge_troll))
* From your forked repo, find the link to clone it to your local machine:
   * GitHub provides three links for forking a repo: https, ssh, and git read-only. The https link is generally easier to use (requires less set-up).
   * Copy the provided link, for instance: https://github.com/yourname/bridge_troll.git
* Open a shell window on your computer, and clone the repo by pasting in the link

```git clone https://github.com/yourname/bridge_troll```
   * This creates a new directory on your machine, with the entire git repo copied (cloned) to your local machine
* Change into the newly created directory: ```cd bridge_troll```
   * **NOTE:** Changing into this directory sets rvm to use a ruby version for this project.  If you have other shell windows open, check the ruby version, or either close them and open new windows, or run the same command in the windows: `cd bridge_troll`
* To install all the gems used by the project, run [gems explained](http://santhoshthepro.in/learning-ror-part-7-ruby-gems-explained)
   * ```bundle install```
   * if you get an error and don't have a bundler installed run: ```gem install bundler```
* To create and migrate the database, run
   * ```rake db:create:all```
   * ```rake db:migrate```
   * See Common Errors if running rake gives errors.
* You will need to install phantomjs for tests to run successfully.
   * On OSX with Homebrew:
       ```brew update```
       ```brew install phantomjs```
* To start the web app
   * ```rails server``` or ```rails s```
   * Go to http://localhost:3000/ in your browser and play with the app.
* To start the rails console
   * ```rails console``` or ```rails c```
   * Enter ruby commands in the rails console to find out how objects behave.  For example `User.count` `User.all`
* When a new user is created, if email confirmation isn’t working yet, enter the following in the rails console:
    ```User.last.confirm!```


###Using Git & GitHub
* Steps to Merge and Make Pull Request   ---   https://help.github.com/articles/fork-a-repo
    ```git checkout -b my_branch```
* To keep track of the original repo, you need to add another remote named upstream:
    ```git remote add upstream https://github.com/railsbridge/bridge_troll.git```
* Make some changes to file to add the features you want.
* *Test* the features you added or changed.
* Pull in changes not present in your local repository, without modifying your files

```git fetch upstream```
* Merge the changes to your working files.

```git merge upstream/master```
* *Test again.*
* Add the files to git. Tell git that you changed these and you want to get ready to commit those changes
    ```git add .```
* Commit the changes locally
    ```git commit -m “a brief message (~80 characters) describing your commit”```
* fetch/merge upstream (see below)

```git push origin my_branch```
* Send a Pull request
   Press “Pull Request” button, enter title and description on the popup window.  
   Wait for comments, discussion etc.
* Clean up/Delete your fork

###Errors

#### Finding answers to bugs
If you run into any issues, take a look around the interwebs (you’d be surprised how much time professional software developers spending googling questions). If you don’t find an answer that works for you, you can ask a question yourself on StackOverflow, and then if that gets you nowhere, feel free to ask the aforementioned Google Group.

#### Common Errors
* rake [anything]: try prepending rake tasks with “bundle exec”
   * in other words, instead of running `rake db:create`, run `bundle exec rake db:create`
   * to learn more about why, see: https://rvm.io/integration/bundler/

### Finding a feature to add
Then, have a look at our [feature backlog](https://www.pivotaltracker.com/projects/608983). Pick an issue to work on, fork the project, and then make your changes, merge upstream, and send a pull request.


## Setting up for development

You'll need [rvm](http://rvm.beginrescueend.com).  We're using Ruby 1.9.3-p125 and Rails 3.2.11, and there's an `.rvmrc` file which should help make sure you are using the right Ruby version.


## Running tests

Features may be tested using RSpec.  
   * [RSpec documentation](https://www.relishapp.com/rspec).
   * See the `spec/` directory in railsbridge for examples.  