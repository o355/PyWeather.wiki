Git's great. I love it. Installing PyWeather from Git is simple.

First, downloading PyWeather. Say the command with me...`git clone https://github.com/o355/pyweather.git`! Hurray! Most of the time, doing this should end up downloading PyWeather into a folder called `pyweather`, but if you want to be 110% sure Git will, add `--depth=1` to the end of the command.

Alright, get into that directory (psst...`cd`), and it's time to choose. Do you want a semi-stable release, or live on the edge with bleeding-edge development updates.

If you want semi-stable updates (this is a beta, after all), you'll want to checkout to a release. As of right now, 0.5-beta is the latest release. Checking out is simple. Say the command with me...`git checkout 0.5-beta`!

(beginning with PyWeather 1.0, the release tags will start with a `v`.)

If you want to checkout to a different release, find the release tag used on the releases page, and just check out to the tag.


If you want bleeding-edge development updates...you do nothing! I automatically update the master branch (because I'm a git noob) with the latest updates. If you got checked out to a release, and want to come back to the development updates, doing `git checkout master` will do you well.

If you end up going this route, doing `git pull` every day or two will make sure you have the latest updates.