In 3 versions of PyWeather, critical bugs showed up, which required a critical bug fix. Starting with 0.6.2 beta, an extensive QA process is getting implemented into PyWeather. While this may increase the time between releases, the overall amount of bugs should be reduced drastically. Here's how the QA works.

## Platforms
PyWeather is tested fully on 6 platforms, and with different Python versions.

* Fully tested on Windows 10 - Python 3.6.3
* Fully tested on macOS 10.13 High Sierra - Python 3.6.3
* Fully tested on Ubuntu 16.04.3 LTS - Python 3.5.1
* Fully tested on Raspbian 8 - Python 3.4.something
* Fully tested on Raspbian 9 - Python 3.5.2
* Fully tested on FreeNAS 11 - Python 3.6.1

## QA variants
3 variants are used when doing a QA of PyWeather on each platform.

* A brand new install, hitting enter all the way through (except when I need to enter my API key)
* A brand new install, with random entries for configuration options
* A clean install of the previous version of PyWeather, hitting enter all the way through, upgraded by running configupdate.py

## The tests
On each platform, and variant, different types of runs are completed to test PyWeather.

For the new install variants and random config variants, PyWeather is tested with 3 random US locations, 1 random CA location, and 2 random EU locations (1 UK, 1 France). In addition, 6 random PWSes are selected, in which the location of the PWS is selected from a random city.

Most features are tested each time, except for the radar feature (tested once), flagging all data for refresh (tested once), and hurricane data (tested once).

For favorite locations, new locations are added depending on the run. 3 normal locations and 2 PWSes are made favorite locations, and then are queried at boot. No feature testing is conducted.

The current location feature is tested once with the random config variant, and the hurricane nearest city feature is tested once alongside the random config variant.

For the upgraded variant, the previous version of PyWeather is downloaded with all normal config options, and then upgraded through git and by manually running configupdate.

When testing the configsetup script, it's done once on the updated variant. The config file is deleted, and then set up again with the script. 

## Other notes
* The pip updater and auto installer is tested one time. The other times libraries are pre-installed.
* The radar function is tested only on Windows/Mac OS X (Raspbian and FreeNAS QAs are done in an SSH terminal), and are tested once. All zoom levels are tested, before and after a cache clear.
* QA usually takes a month or so. At the beginning of QA, I'll usually find lots of bugs that'll take weeks to fix, but afterwards things are usually smooth-sailing.