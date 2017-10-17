**Warning: Watch your step! This document is incomplete. I'm attempting to type up 5 sections/day of detailed documentation**

If you're wondering how PyWeather works out of plain curiosity, or for working on pull requests, you've come to the right place. PyWeather has multiple "sections" of code that do different things. When reading the main script, `pyweather.py`, you'll see comments indicating each section of PyWeather. Let's begin!

**A few important comments:**
At any point where you'll see `<>`, that indicates a point where a thing is variable. As an example...

`apikey = <APIKEY>.`

In this example, `<APIKEY>` is referring to the user's API key, which we'll say is `12345`. The `<>` denote the variable strings, and aren't actually in the real code. As a wrap up, `apikey` is `12345`, from the block of code above. Hope this makes sense.

## Section 0 - The license
Arrays start at 0, so we'll start here. This area is to show a condensed version of the GNU GPL v3 license that PyWeather uses. Another beta code notice is also provided.

## Section 1 - Importing
Importing libraries! The first four lines of the import process are importing standard libraries for PyWeather's functionality. `configparser` is used to parse the config file, `subprocess` is used in the updater, `traceback` is used to print tracebacks, and `sys` is used for exiting PyWeather, and other activities.

Past that, we try to import the library `requests`. You'll note that it's in a `try, except ImportError` block, since requests isn't standard on every platform.

After that, we import more libraries. `json` for parsing json files, `time` for cache timing.

We then import the `init, Fore, Style` parts of `colorama` for color styling. You'll notice the catch for an import error, if the library isn't installed.

More libraries are imported, and I'll explain the different libraries below:
* codecs - No longer in use, but was used to change the codec of a .json file to UTF-8 (AKA making Wunderground's API response readable)
* os - Used generally around PyWeather
* randint - Used for the jokes part of PyWeather
* geopy/GoogleV3 - Used for locating user inputs through Google's geocoder
* halo - Used for the spinner

With all the libraries imported, we can continue!

## Section 2 - Load the versioninfo.txt file
You'll find this block of code around PyWeather. This section will attempt to load the version identifier for the user. The version identifier is used throughout PyWeather, and is a small .txt file containing what version of PyWeather the user is running.

If the file can't be loaded, we erase the file (`open('updater//versioninfo.txt', 'w').close()`), and make a new one with the present version.

## Section 3 - Define the config file
The first line of code defines `config`, which is the backbone for all config-related code. The second line loads the configuration file.

## Section 4 - Check for a provisioned config file
To check if a user has a valid configuration file, I use some clever tricks to get away with this. The line defining `configprovisioned` will run if their configuration file was fully provisioned by the setup script, or the config setup script. I understand that this can be reverse engineered, but I let that slide as I want PyWeather to be easily hackable.

I use a broad `except` error here, but this will be changed. Anywhom, the code will catch the configuration error, and will ask to have the configuration file provisioned.

## Section 5 - Load the config file
Right now, this section of code is a mess. It's one gigantic try/except block, and it loads about 30 configuration options. We set certain variables to `config.get<type>('<SECTION>', <KEY>)`. `<type>` is optional, and it's mostly used to ensure what we're loading is a boolean, float, or int. Otherwise, an error is thrown. `<SECTION>` and `<KEY>` are used to locate what option we're loading.

If loading one configuration option fails, the code in the `except` block will set all variables that pertain to the config file to their defaults. A block of text is printed to the user, along with the traceback of the error. At this point, we don't know if the user had tracebacks on in their config file, so we print it regardless. 
