Here's an example of a screensaver that uses the screenshot URL, but doesn't
involve any extra libraries or complicated code. The main code all fits into a
pretty simple HTML file:

```
<!DOCTYPE html>
<html>
  <head>
    <title>Screen Flipper</title>
    <style>
			// rotate any images by 180 degrees to flip them upside down
     img {
       transform: rotate(180deg);
     }
    </style>
  </head>
  <body>
  	<!--- here is where we will put our image --->
    <img id="screen" />
  </body>
  <script>
		// this little javascript snippet will parse any incoming URL
		// parameters and place them in the window.urlParams object.
		// you can read the width/height of the screen and some other helpful values here
		window.urlParams = window.location.search.split(/[?&]/).slice(1).map(function(paramPair) {
			 return paramPair.split(/=(.+)?/).slice(0, 2);
			}).reduce(function (obj, pairArray) {            
			 obj[pairArray[0]] = pairArray[1];
			 return obj;
			}, {});

		// find the image
		var img = document.getElementById("screen");

		// decode the incoming URL
		var url = unescape(decodeURIComponent(window.urlParams.screenshot));
		img.src = url;
  
  	// set the width/height of the image to match the width/height specified as incoming URL parameters 
		if ( typeof(window.urlParams.width) !== "undefined" ) {
			img.width = window.urlParams.width;
			img.height = window.urlParams.height;
		}
  </script>
</html>
```

Then, the saver.json would also be simple and look like this:

```
{
  "name":"Screen Flipper",
  "description": "Flip the screen",
  "author": "Colin Mitchell",
  "source": "index.html"
}

```

That's it!
