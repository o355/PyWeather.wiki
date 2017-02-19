# Setting up PyWeather

You can set up PyWeather in one of two ways. Automatic (using the setup script), or Manually (using the instructions below).

## Automatic setup

## Manual setup

PyWeather requires a decent amount of stuff to work properly.

You'll first want Python 3. PyWeather DOES NOT run on Python 2.

Second, you'll need a Wunderground API key. Head over to https://www.wunderground.com/weather/api/, click Explore My Options, click on Anvil Plan, and then make sure the pricing is set to Developer. Every time you use PyWeather, it spits out a decent amount of calls (for lookups, etc), so if you plan on using PyWeather extensively, you may want to get the paid Cumulus plan (it costs $150/mo for the next level up. Yes, it's expensive...but). And no, I'm not adding the ability to get around that restriction by using different API keys every time. You go code that in yourself.

If you do somehow use PyWeather around 50-60 times a day, Wunderground supplies you with "Raindrops", which act as a safety net if you manage to exceed 10 calls/minute and/or 500 calls/day. You can not hit this limit by not telling PyWeather to fetch the weather a ton of times. Wunderground gives you a nice little raindrop every week.

As of the current state of PyWeather, it uses 3 calls at start, but this will obviously increase as time goes on.

Alright, enough blabber. Sign up for account, do the email confirmation (fair warning, it takes a few minutes for the confirmation email to hit), and get your API key.

Next up, create a file called "apikey.txt" in the base directory of PyWeather. Copy + paste your API key in there, and don't fire up PyWeather.

Here's where the fun slightly comes in. You're going to want to install these 3 libraries via PIP. If you don't have PIP: http://bfy.tw/A7M3

Next, open up some sort of command prompt, and type in these 3 commands:
```
pip install colorama
pip install geopy
pip install geocoder
```

Windows users: If you're having trouble getting PIP to work in a command prompt, make sure that Python is loaded up in your PATH, or use this helpful link: http://bfy.tw/A7MI

Raspberry Pi users: Make sure you use `pip3 install` instead.

Alright, now that you have all those libraries, finally, FIRE UP PYWEATHER!

(Windows users, for the love of the Python gods, PLEASE PLEASE PLEASE PUT PYTHON IN YOUR PATH! This link should help you out with that: http://bfy.tw/A7MN)

Double click PyWeather. In a Linux terminal?
`python3 pyweather.py`

Input your location, and shabam! You did it! PyWeather is set up and ready to rumble. Make sure you check back on GitHub often as I do push updates to PyWeather that adds new features and may remove/add stability (at least for the time being)