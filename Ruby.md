# Ruby

## Installation on mac
* Install xCode on App Store
* Open the terminal and do the license agreement
  * sudo xcodebuild -license
* Install the Homebrew (https://brew.sh/)
  * copy the follow command to terminal
  * ```/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"```
* Install Ruby
  * Install RVM first
    * ```\curl -L https://get.rvm.io | bash -s stable```
  * Start using RVM
   * ```source /Users/Scity/.rvm/scripts/rvm```
  * Verify the RVM is installed 
    * ``` rvm | head -n 1```
  * Install ruby
    * ```rvm use ruby --install --default```
  * Install rails
    * ```gem install rails --no-ri --no-rdoc ```
  * Check the rails version
    * ```rails --version```

## Create New Rails application
* ```rails new test_app```
* ```cd test_app```
* ```bundle exec rails server```



## Reference
* https://www.youtube.com/watch?v=3Lp5XP8pWkU