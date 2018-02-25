If you're coming here from the PyWeather updater, hi! Sorry for any confusion over the new updater. Let me quickly explain:

Between versions 0.5.2.1 and 0.6.2 beta of PyWeather, I had coded in a horribly incompatible and hacky updater that never worked. Issues occurred every time when updating, and it was a terrible mess.

I tried to mitigate some effects of config file updating by introducing a whole new config file backend with PyWeather 0.6 beta, but this still didn't mitigate updater issues. I removed the Git updater code in 0.6.3 beta.

Beginning with 0.6.4 beta, you'll be able to use the brand spanking new Universal PyWeather Updater (or UPU for short). It's a complete refactor of the old updater, with the main feature being it's compatibility on any OS, while also maintaining compatibility with manual Git updating. In addition, the new updater also allows for endless possibilities for release branches, so that users can test the latest versions of PyWeather, and report bugs, etc.

The new updater also allows for further update information and branches with the PyWeather Updater API v2. The new API is a future-proof API that attempts to maintain compatibility, and allow for future branches down the road.


Some changes from the old updater:
* Instead of using Git for updates, now a small (usually under 1 MB) .zip is downloaded and extracted. In 99% of cases, this part takes just a few seconds.
* `configupdate.py` is still the backbone of config updates.
* The old .zip download method is still available with a config option.
* The updater depends more on the updater API, which may be of concern to people. However, the API is only used for checking for updates, and to list API branches when a user requests to change their branch. In addition, the API is used when opening the branch selection menu to validate if the user is on a branch that exists, but does not impede functionality.

We hope that these changes improve your experience when updating PyWeather. If you'd like to suggest a change or improvement, please consider making an issue report here on GitHub.