
If you want to run the code, there's a few steps involved. Once you
clone the repository, you'll need to install any dependencies, compile
a few things with grunt, and compile a couple modules. It will look a
little like this:


First, clone the code:
```
git clone git@github.com:muffinista/before-dawn.git
cd ./before-dawn
```

The root directory of the repo contains a bunch of scripts for building the application, some tool scripts, tests, etc. The main application is in the `app` directory. You'll need to cd into that directory and install some node modules:

```
cd app
npm install
```

Next, you might need to rebuild a module to work with Electron. Basically,
Electron and Node don't always have the same internal version of the V8 JS
engine, so you need to recompile this module to get it to work with Electron:


```
./node_modules/.bin/electron-rebuild -w node-system-idle-time
```

The preferences window uses some React code and needs to be compiled
if you make any changes. Running `grunt` will handle the compilation
for you.

```
grunt
```

At this point you are ready to run the app!

```
npm run

```

Once you've got your setup in place, you only need to run grunt if you change something in `prefs.jsx`.

## Command-Line Options

There's a few command-line options to make things easier. You can use them like this:

```
npm start -- --debug --screen=prefs
```

- `--debug` will start the application with the JS console open. Also, 
if/when a screensaver activates, it will be in a window with the developer 
tools available, rather than in full screen mode, and the saver won't close
when you move the mouse or touch a key -- this can be handy for testing.
- `--screen=prefs` will start the app and open the preferences window automatically.
- `--screen=about` will open the about window automatically.
- `--screen=saver` will open the screensaver automatically.

