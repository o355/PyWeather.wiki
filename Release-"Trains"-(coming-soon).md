Once PyWeather is "done", somewhere around 0.10.4 beta, I'll begin to split up branches, along with customizing the updaters to follow this "train" schematic.

I'll have 0.10.x LTS (assumed), then 1.x releases. 0.10.x releases will be "LTS" releases, getting bug fixes, but no new features.

1.x releases will be new, mostly stable releases, just like things work now. However, things will work differently, and so will the branches, too.

The future branch list will call for:
* 0.10-STABLE - The branch where stable code exists, and will also correspond with release tags.
* 0.10-RC - The branch where RC code exists.
* 0.10-INDEV - The branch where the indev work for 0.10.x stable versions will be done.

* STABLE (master) - The stable branch of PyWeather with the latest releases.
* RC - The RC branch of PyWeather with the latest RC releases.
* BETA - The beta branch of PyWeather, generally for milestones while developing.
* INDEV - The branch where the indev work for new PyWeather versions will be done.

Once PyWeather 2.0 comes out, PyWeather 1.x will eventually evolve into an LTS release, just like 0.10.x will. At this time, the 0.10.x LTS branch gets unsupported.

See something new? After PyWeather reaches 1.0, I'll be doing release candidates. My way of doing it is slightly different than other ways.

RCs will basically be the equivalent of betas, and I'll release them as I continue to work on a new version of PyWeather. 

As an example:
```
1.0 -> Stable release of 1.0
* begin work on 1.0.1 *
1.0.1-beta1 -> around ~50% of features that are supposed to be implemented into 1.0.1 are implemented
1.0.1-beta2 -> 100% features are implemented to 1.0.1. QA testing begins, and lasts a few days.
1.0.1-RC1 -> QA testing continues, but an RC is marked whenever bugs are found.
1.0.1-RC2 -> Same as above.
1.0.1 (stable) -> Stable release of 1.0.1
```

However, for the LTS branches, things will look a little different:
```
0.10.4 LTS -> Stable release of 0.10.4 LTS
* begin work on bug finding (0.10.5 LTS)
(notice how on RCs, there isn't an LTS tag. This is intentional.)
0.10.5-RC1 -> Bugs have been found, more bug hunting to come
0.10.5-RC2 -> Same as above
0.10.5 LTS -> Stable release of 0.10.5 LTS
```

Confusing? It is, but I feel as if this is how things will have to go down the line. PyWeather is in a beta, so I feel as if it's fine having the master branch being the indev branch, and release tags helping out.