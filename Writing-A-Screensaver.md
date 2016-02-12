# Writing Screensavers

Writing a screensaver for Before Dawn is just about as simple as building
a web page. There are a few steps:

- setting up your local environment
- creating a folder to hold your work
- writing the HTML/etc
- add a saver.json file
- profit!

## Getting Set Up

In the preferences window, you can specify a custom directory to load screensavers from. It needs to be a JSON array and will look a little like this:

```
Local Sources:
["/path/to/your/directory"]

```

If you were planning to add your work to Before Dawn, then you could clone the before-dawn-screensavers repo, and specify the path to it here.


Once you've created that directory, put another subdirectory in it to hold your screensaver:

```
/path/to/your/directory/flying-coffee-makers
```

This directory should hold any assets for your screensaver -- any HTML or javascript, any images, etc.

**NOTE:** you can copy a starter template from the [before-dawn-screensavers](before-dawn-screensavers) repository.

Finally, to get Before Dawn to recognize your work, you will need to
create a JSON file that describes your screensaver. In the folder
where you created your screensaver, put a file named `saver.json` with
content that looks something like this:


```
{
  "name":"Flying Coffee Makers",
  "description": "Enjoy a bunch of coffee makers flying through space",
  "aboutUrl": "http://muffinlabs.com/"
  "source": "index.html"
}
```

The name, description, and aboutUrl fields are used when displaying all the
screensavers in the preferences window. The `source` key specifies what to
load when running your screensaver. It should either point to an HTML file in
your directory, or if you want to host your screensaver on a webserver, it
should be a URL pointing to that location.

When Before Dawn loads, it will scan the contents of any specified
directories for files named `saver.json` and will use the content of
those files to generate the list of screensavers in the preferences window.

There are a few other optional parameters that will be used if provided, and
you can also specify any **options** that the user can tweak to control how
the screensaver runs.


### Handy Parameters

When your screensaver is loaded, Before Dawn will pass several parameters to
the file or URL that you specified in saver.json. These variables include:

 - **width** - the width of the screen
 - **height** - the height of the screen
 - **platform** - the platform/operating system
 - **preview** -- if true, this is running as a preview in the prefs window
 - **screenshot** -- a local URL to a screenshot of the screen, taken right before the screensaver was activated. You can use this to write a screensaver that manipulates the appearance of the user's screen. This parameter will be encoded and you'll need to escape it. You can see an example of this in the [Screen Flipper](https://github.com/muffinista/before-dawn-screensavers/blob/master/flip-screen/index.html) screensaver.


It will pass them as query params on the URL just like so:

```
index.html?width=800&height=600&platform=darwin&preview=0&screenshot=etc
```


Before Dawn will also pass in any custom parameters that you specified.

### Custom Parameters

