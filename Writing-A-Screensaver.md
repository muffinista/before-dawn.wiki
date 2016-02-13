# Writing Screensavers

Writing a screensaver for Before Dawn is just about as simple as building
a web page. There are a few steps:

- setting up your local environment
- creating a folder to hold your work
- writing the HTML/etc
- add a saver.json file
- profit!

## Initial Setup

Before you can add a screensaver, you'll need to tell Before Dawn how to load it.

In the preferences window, you can specify a custom directory for your
screensavers. There's a little file picker widget there you can use to find
your path. Once you're done, the input field will be a JSON array and will
look a little like this:

```
Local Sources:
["/path/to/your/directory"]

```

If you were planning to add your work to Before Dawn, then you could clone the
before-dawn-screensavers repo, and specify the path to it here. If you do
this, you might want to remove the 'Github Repo URL' option -- otherwise
you'll be loading the same screensavers twice.


Once you've created that directory, put another subdirectory in it to hold
your screensaver:


```
/path/to/your/directory/flying-coffee-makers
```

This directory should hold any assets for your screensaver -- any HTML,
Javascript, CSS, and assets you need to render your screensaver.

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

The name, description, and aboutUrl fields are used to display a little
information about the screensavers in the preferences window. The `source` key
specifies what to load when running your screensaver. It should either point
to an HTML file in your directory, or if you want to host your screensaver on
a webserver, it should be a URL pointing to that location.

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

You might want to have some configurable options for your screensaver. For
example, you could have a screensaver that loaded a user-specified URL. You
might want to have some options to configure the frame rate or allow the user
to control how much CPU your screensaver uses.

Before Dawn has a few simple options for this that you can specify in the JSON
file for your screensaver. There is an optional `options` section where you
can specify fields that you would like the user to be able to control in the
preferences window. At the moment, there are two kinds of fields: **text** for
text entry, and a **slider** for numeric values.

Here's a text example from the run-url screensaver:

```
  "options":[
    {
      "name": "load_url",
      "type": "text",
      "description": "url?"
    }
  ]
```

And here's a slider from the emoji starfield screensaver:

```
  "options":[
    {
      "name": "density",
      "type": "slider",
      "description": "how dense?",
      "min": "1",
      "max": "100",
      "default": "75"
    }
  ]
```

You can add these parameters to your JSON file, and then the user can alter
them in the preferences window. Then, when your screensaver is loaded, those
parameter will be passed on the URL like this:


```
index.html?width=800&height=600&platform=darwin&preview=0&load_url=foo&density=100
```

