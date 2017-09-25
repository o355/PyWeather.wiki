After 3 times that I had critical issues pass QA for PyWeather, starting with 0.6.2 beta, an extensive QA process is getting implemented into PyWeather. While this may increase the time between releases, the overall amount of bugs should be reduced drastically. Here's how the QA works.

## Platforms
PyWeather is tested fully on 6 platforms.

* Fully tested on Windows 10
* Fully tested on the latest version of Mac OS X
* Fully tested on Ubuntu 16.04.3 LTS
* Fully tested on Raspbian 8
* Fully tested on Raspbian 9
* Fully tested on FreeNAS 11

## QA variants
3 variants are used when doing a QA of PyWeather on each platform.

* A brand new install, hitting enter all the way through (except when I need to enter my API key)
* A brand new install, with random entries for configuration options
* A clean install of the previous version of PyWeather, hitting enter all the way through, upgraded by running configupdate.py

## The tests
On each OS, PyWeather is tested by randomly selecting 5 US locations, and going through most PyWeather functions. On each function, data is presently NOT inspected, but may be down the line. I'm mainly looking for crashes, or other oddities.

## Other notes
* The pip updater and auto installer is tested one time. The other times libraries are pre-installed.
* The radar function is tested only on Windows/Mac OS X (Raspbian and FreeNAS QAs are done in an SSH terminal), and are tested once. All zoom levels are tested, before and after a cache clear.
* QA usually takes a month or so. At the beginning of QA, I'll usually find lots of bugs that'll take weeks to fix, but afterwards things are usually smooth-sailing.