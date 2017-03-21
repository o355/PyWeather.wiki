PyWeather _should_ work anywhere a Python 3 shell, and 3 PIP libraries can run. _**Should.**_

Here's where PyWeather works, and doesn't work, based on my testing. If you have your own OSes that PyWeather works on, report an issue, I'll add it to this list.

## Compatible with...
* Windows 8.1
* Windows 10 Pro
* Ubuntu Server 16.04 LTS
* Kubuntu 16.10

## Incompatible with...
* Termux for Android (tested with a LG G2 Verizon on CyanogenMod 13. Gets stuck on fetching the API, even though the phone has an internet connection.)
* FreeNAS (no known way to get Python 3 on FreeNAS 9.10, maybe FreeNAS 10 will get Python 3)