# Setting up PyWeather

You can set up PyWeather in one of two ways. Automatic (using the setup script), or Manually (using the instructions below).

## Automatic setup

As of PyWeather 0.3 beta, PyWeather comes with a setup script (named setup.py), in which you can run. This setup script will basically run through...

* Checking for Python 3
* Checking for PIP (and installing it if it doesn't exist)
* Installing necessary libraries
* Guiding you to obtain an API key (with detailed instructions)
* Checking your connection to make sure the geocoders/API isn't blocked

All you have to do is execute the script, and it does everything for you.

## Manual setup

PyWeather requires a decent amount of stuff to work properly.

You'll first want Python 3. PyWeather DOES NOT run on Python 2.

First, download PyWeather. You can download it using the ZIP file on the releases screen, extract it, you get it. Or, if you're on Linux...

`git clone https://github.com/o355/pyweather.git --depth=1`

Second, you'll need a Wunderground API key. Head over to https://www.wunderground.com/weather/api/, click Explore My Options, click on Anvil Plan, and then make sure the pricing is set to Developer. If you plan on using PyWeather frequently (aka more than 150 times a day/3 times a minute), you may want to consider getting a paid API key. (view the "Limits of Wunderground's API page" for more)


Alright, enough blabber. Sign up for account, do the email confirmation (fair warning, it takes a few minutes for the confirmation email to hit), and get your API key.

Next up, create a file called "apikey.txt" in the base directory of PyWeather. Copy + paste your API key in there, and don't fire up PyWeather.

Here's where the fun slightly comes in. You're going to want to install these 3 libraries via PIP. If you don't have PIP: http://bfy.tw/A7M3

Next, open up some sort of command prompt, and type in these 3 commands:
```
pip install colorama
pip install geopy
pip install geocoder
```

Windows users: If you're having trouble getting PIP to work in a command prompt, make sure that Python is loaded up in your PATH. When you installed Python, there should of been an option to add Python to your PATH. Or use this helpful link: http://bfy.tw/A7MI. Or, get Linux.

Raspberry Pi users: Make sure you use `pip3 install` instead.

Alright, now that you have all those libraries, finally, FIRE UP PYWEATHER!

(Windows users, for the love of the Python gods, PLEASE PLEASE PLEASE PUT PYTHON IN YOUR PATH! Again, if you didn't add it to your PATH when you installed Python, this link should help you out with that: http://bfy.tw/A7MN. Or, better yet, install Linux!)

Double click PyWeather. In a Linux terminal?
`python3 pyweather.py`

Input your location, and shabam! You did it! PyWeather is set up and ready to rumble. Make sure you check back on GitHub often as I do push updates to PyWeather that adds new features and may remove/add stability (at least for the time being).
