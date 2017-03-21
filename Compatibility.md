PyWeather _should_ work anywhere a Python 3 shell, and 3 PIP libraries can run. _**Should.**_

Here's where PyWeather works, and doesn't work, based on my testing. Of course, this is a non-comprehensive list of OSes that work with PyWeather, and there are hundreds of OSes that will work with PyWeather that aren't on this list.

If you want to report that an OS is compatible with PyWeather (linux distro, etc), report an issue.

## Compatible with...
* Windows 8.1
* Windows 10 Pro
* Ubuntu Server 16.04 LTS
* Kubuntu 16.10
* Debian 8.7

## Incompatible with...
* Termux for Android (tested with a LG G2 Verizon on CyanogenMod 13. Gets stuck on fetching the API, even though the phone has an internet connection. I'm going to remove the safety nets and see what truly happens)
* FreeNAS (no known way to get Python 3 on FreeNAS 9.10, maybe FreeNAS 10 will get Python 3)