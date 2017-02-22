Oh, hey! Wondering about the limits of Wunderground's API? Alright then.

## API calls

Wunderground is nice enough for developers to have lots of weather data, but they can only call data 500 times/day, and 10 times/minute. Seems like plenty enough, right? Maybe not for some people. I assume 99.8% of the population only checks the weather a few times a day, and not 150 times/day. 

### Raindrops

Wunderground implemented raindrops I don't know when ago, but it lets you temporarily go over your API limit (for those days you rapidly refresh PyWeather). I assume it works as such:

in the span of 60 seconds:

refresh PW (3 calls) -- 10 seconds -- refresh PW (3 calls) -- 10 seconds -- refresh PW (3 calls)

that's 9 calls in 30 seconds, so if you don't have raindrops (or they didn't exist), the next time you called the API, it'd give you a denial of service error, or something like that. I assume the raindrop gets applied in that one minute.

Or...

in the span of 24 hours:

you manage to make 498 API calls (refreshing PyWeather 166 times)

I assume Wunderground issues a raindrop for the rest of the day, but not to exceed 10 calls/minute with that raindrop.

I actually don't know anything about raindrops, I assume this is how they work.

## Paid API keys

Wunderground has interesting paid API tiers. To unlock the full PyWeather potential, you would have to pay $300/mo for 100 calls/minute (that's akin to refreshing PyWeather every 2 seconds, which is about impossible), and for 5000 calls/day (akin to checking the weather 1,666 times during the day, or once every 51 seconds). Wunderground is more reasonable with the Cumulus plan, that's $20/mo for the same amount of calls, but with less data.

If you want a paid plan, it's up to you to code out the parts of PyWeather that don't suit your plan. I may release modified versions of PyWeather that align to the different plans, but this is a far-fetched feature, so it may not come around.

PyWeather is open source and forkable. I actually encourage you to fork PyWeather, and share your up-to-date modified version of PyWeather with cut down features.

## Circumventing the API limits

If you are slightly smart, you may think, "well, why can't I sign up for multiple API keys, and use them sequentially to circumvent the limits".

A) That's a really bad idea

B) I condemn doing such a bad idea

I'm not going to implement a way to circumvent the API limits using different API keys. PyWeather is open source, and again, forkable. Make your own version of PyWeather that circumvents their limits, but I'm not the one to blame if you get in trouble.