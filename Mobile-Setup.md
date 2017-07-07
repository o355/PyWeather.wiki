We live in a mobile world, I get it. Getting PyWeather on your phone is possible, just with a bit more effort.

## Android phones
Android users, you have it easy.

You'll want to install an app called Termux, which emulates Linux on your phone, basically. You'll get a command prompt, and you'll want to perform a few commands.

```
apt update
apt full-upgrade
apt install python git
pip install requests
```

Then, perform these commands:
```
git clone https://github.com/o355/pyweather.git
cd pyweather
git checkout 0.6.0.1-beta (don't do this command if you want indev code)
```

Finally, run `python setup.py` to run PyWeather setup. Termux's Python doesn't want to round numbers, which is odd. I may release a fix eventually.

If your phone can't run Termux, I wouldn't recommend installing QPython3, at least from my experience. It forgoes a lot of basic libraries used in PyWeather, and getting the project to run in QPython3 is a huge pain. It might be possible.

## iOS devices
I'm not an iOS fan, and I don't know of a Termux alternative, or of any Python 3 apps that also somehow enable you to download GitHub code, and install pip libraries.

Create an issue if there is an app that fits these requirements on iOS.

## If all else fails...
Use a mobile SSH app. There are lots of good ones on Android/iOS, along with other platforms (Termius for Android/iOS is a personal favorite). Have a Linux box with SSH access that runs PyWeather, and use that. Most systems that can run an SSH server also have support for PyWeather (most, you know, cause home routers have SSH, and they can't run PyWeather)

