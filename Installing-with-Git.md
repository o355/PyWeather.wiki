PyWeather 99% supports installing with Git. It's pretty easy to install with Git, and switch to different versions on the fly.

To clone PyWeather, run `git clone https://github.com/o355/pyweather.git`. As the project gets bigger, it'll take longer to clone PyWeather.

When it comes to checking out to a stable version, it's pretty simple. Doing `git checkout 0.4.2-beta` gets you to 0.4.2 beta. There is no `v` prefix for any release tag (my fault!). Betas are suffixed for `-beta`. 

For example...
`git checkout 1.0.0` checks you out to 1.0.0.
`git checkout 0.4.2-beta` checks you out to 0.4.2.

To get back to the development channel (the master branch...for now), do `git checkout master`. 
