If you want to experiment with building your own copy of Before Dawn,
you'll need to do a few things:

* [Install Node](https://nodejs.org/en/download/)
* Install `grunt-cli` `sudo npm i -g grunt-cli`
* Install any packages you might need to build the application. On
  Ubuntu, something like `sudo apt-get install libx11-dev libxss-dev
  icnsutils graphicsmagick` will work. You might need to install other
  dependencies on Windows or OSX.

There might be a few more steps involved on Windows. 

* [Install Node](https://nodejs.org/en/download/)
* [Install git](https://git-scm.com/download/win)
* Install `grunt-cli`: `sudo npm i -g grunt-cli`
* Install `windows-build-tools`: `npm install -g --production windows-build-tools`

Once you've done that, there's a script at `tools/build-packages.sh` which can be used to build the project. It should work in OSX and Linux, and on Windows using Git Bash.
