Beginning with 0.6.4 beta, release candidates will soon come to fruition. You'll be able to test the latest PyWeather releases before anyone else!

**This information is currently useless until March 2018.**

Before we get started, here's some information you'll want to know about RCs.

## Downloading release candidates
It's easy to get release candidate versions of PyWeather. Beginning with 0.6.4 beta, you can change your release channel in the updater to "rc" in the config file. You can also download an RC release from the releases tab on PyWeather's GitHub page.

## RC release schedule
While I don't have exact dates, here's how RC releases are generally structured, assuming we're on a 2-month release schedule.

You can expect the first RC about 40 days after the release of the previous version of PyWeather. RC1 will gave gone through no QA, and will be extremely buggy!

RC2 is the release that comes out after initial QA (about 7 days after RC1). At this point, RC2 is released after Windows 10 QA has wrapped up, which covers about 80% of bugs found in QA.

RC3 is released about half way through QA, and is released about 14 days after RC1).

RC4 is released once there is one OS to do QA on, and is usually released about 17 days after RC1, and about 3-4 days before the official PyWeather release.

## Updating to a release candidate from a normal version of PyWeather
Let's say you're on 0.6.3 beta and want to update to 0.6.4 beta RC1. The only way to do this is to download the RC release from the releases tab.

**Please note: When you download a RC release from the releases tab, the PyWeather Updater will be automatically set to the RC channel for updates. 

## Updating from a release candidate to another release candidate release
Run the integrated PyWeather updater! You can also use Git:

```
git fetch
git checkout 0.6.4-beta-rc# (where # represents RC release number)
```

RC releases generally require no configuration file changes when you're jumping from RC release to RC release, but it's better to run configupdate.py anyways.

## Updating from a normal version of PyWeather to a release candidate
If you're coming from 0.6 - 0.6.3 beta, you'll want to download the latest RC release .zip file in the releases tab, and extract its contents. Run `configupdate.py` after that.

If you're using git:

```
git fetch
git checkout 0.6.4-beta-rc# (where # represents RC release number)
```

Change the version number as needed. The releases tab also shows the release tag as well.

## Updating from a release candidate to a normal version of PyWeather
Use the integrated PyWeather updater. If you're using git:

```
git fetch
git checkout 0.6.4-beta (or whatever release you're upgrading to)
```

There shouldn't be any config changes, but do run configupdate.py just in case.


## General guidelines for RCs and using them
RCs are a fun way to get access to new PyWeather features before it hits the mainstream releases.

However, it is not for people who want stability. You'll need to keep in mind when using RCs (especially RC1 or RC2) that nasty bugs will exist!

It's generally recommended that you report issues when using RC releases. If you're doing so, follow the usual report guidelines, but most importantly, include what RC version you're running. 