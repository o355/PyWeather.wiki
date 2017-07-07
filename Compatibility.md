PyWeather _should_ work on any OS where a Python 3 shell, and 3 PIP libraries can run. _**Should.**_

Here's where PyWeather works, and doesn't work, based on my testing, along with a little note. Of course, this is a non-comprehensive list of OSes that work with PyWeather, and there are hundreds of OSes that will work with PyWeather that aren't on this list.

If you want to report that an OS is compatible, or incompatible with PyWeather, please report an issue, along with some testing notes.

## Compatible with...
* Windows 8.1 - No issues. Normal installs work.
* Windows 10 - No issues. Normal installs work.
* Ubuntu 16.04 LTS (and any derivatives, e.g. Kubuntu, Lubuntu) - No issues. Normal installs work.
* Ubuntu 16.10 (and any derivatives, e.g. Kubuntu, Lubuntu) - No issues. Normal installs work.
* Debian 8.7 (and likely other 8.x versions) - No issues. Normal installs work.
* Raspbian 8 - No issues. Normal installs work.
* Termux for Android (versions 0.5.2 and above) - 95% works. Due to some sort of oddity in Termux or WU's API, rounding doesn't occur, but this will get fixed in a future version.
* FreeNAS 11 - 100% works. You have to manually install pip with `wget https://bootstrap.pypa.io/get-pip.py`, then `python3 get-pip.py`.

## Incompatible with...
* Termux for Android (versions 0.5.1 and below) - Spits out a ton of HTTP errors.
* FreeNAS 9.10 - Python 3 not available by default, and pkg seems to not be working.
* Debian 6.0.10 on PPC - Don't ask why this is here. Python 3/pip3 probably aren't available.
* DD-WRT/OpenWRT/Tomato-based routers - You can install Entware, a package manager for embedded devices, but Python 3 is not available.
* Most Python interpreters on mobile, they usually don't have all the available libraries, not to mention PIP for installing extra libraries.