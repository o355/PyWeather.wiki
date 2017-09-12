After 3 times that I had critical issues pass QA for PyWeather, starting with 0.6.2 beta, an extensive QA process is getting implemented into PyWeather. While this may increase the time between releases, the overall amount of bugs should be reduced drastically. Here's how the QA works.

## Platforms
PyWeather is tested fully on 4 platforms, and partially on 1 platform.

* Fully tested on Windows 10
* Fully tested on the latest version of Mac OS X
* Fully tested on Ubuntu 16.04.3 LTS
* Fully tested on Raspbian 8
* Partially tested on FreeNAS 11 (20 locations tested, brand-new install only)

## QA variants
3 variants are used when doing a QA of PyWeather on each platform.

* A brand new install, hitting enter all the way through (except when I need to enter my API key)
* A brand new install, with random entries for configuration options
* A clean previous install, upgraded by running configupdate.py

## The tests
On each OS, PyWeather is tested by randomly selecting 20 US locations using the fake name generator on each OS.

Each time, everything is tested in depth. If there are any bugs, a hotfix will get applied.

## Other notes
* The pip updater and auto installer is tested one time. The other times libraries are pre-installed.