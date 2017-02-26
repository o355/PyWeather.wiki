You may come across an error code in PyWeather from time to time. Here's what they mean.

## Error 38, pyweather.py

**What PyWeather is trying to tell you:** The API key (usually found at storage/apikey.txt) wasn't there.

**Solving the issue:** Make sure a text file exists at storage/apikey.txt, with JUST your API key in it.

## Error 52, setup.py

**What PyWeather is trying to tell you:** After installing a needed library, the setup script cannot confirm the library was installed correctly.

**Solving the issue:** Try rerunning the setup script, or execute the command provided in the error in a command line.

## KeyError, pyweather.py

**What the Python interpreter is trying to tell you:** When parsing the .json files for PyWeather, PyWeather couldn't find a specific row for parsing.

**Solving the issue:** Make sure your API key is valid.