If you want to experiment with building your own copy of Before Dawn,
you'll need to do a few things:

* [Install Node](https://nodejs.org/en/download/)
* [Install Yarn](https://yarnpkg.com/en/docs/install)
* Install any packages you might need to build the application. On
  Ubuntu, something like `sudo apt-get install libx11-dev libxss-dev
  icnsutils graphicsmagick` will work. You might need to install other
  dependencies on Windows or OSX.

There might be a few more steps involved on Windows. 

* [Install git](https://git-scm.com/download/win)
* Install `windows-build-tools`: `npm install -g --production windows-build-tools`

You can run the code with `yarn run dev`. That will run webpack to
compile everything, and then run the app.


