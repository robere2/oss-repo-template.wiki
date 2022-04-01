## Week 1 & 2

Missed these weeks. Wasn't aware at this point and Prof. Turner said we could skip, I believe. However, as a recap, at this point we had not worked much on code yet and mainly worked on branding, presentation, high-level planning, etc.

## Week 3

I spent this week working on researching how Safari browser extensions are made. On the positive side, it looks like Apple has a conversion process for converting extensions from different browser standards. On the negative side, they need to be converted in the first place, and they're converted within XCode. XCode can only be ran on MacOS systems, but fortunately I am the sole teammate with a Mac. I will likely be spending some time developing proper tooling to convert our extension for Apple-based systems. It does look like GitHub has MacOS-based Action runners, so once I have set up the tooling, it will hopefully be possible to set it up with an action for auto-build and deployment.

## Week 4

This week I started working on the backend code to connect it to our external API. There was already some basic boilerplate code added, which I modified to better meet our use-case. I also did a bit of reading on different ways we could scan malicious URLs, since our API has an extreme rate limit. There are a few GitHub repositories with large lists of domains which have malicious scripts/content stored on them, which we could likely use in conjunction with our API.

## Week 5

### Lab 10

Of the three things mentioned, I found the case of Node IPC most interesting. It's my personal belief that science and politics should stay as far apart from each other as possible. For example, it is disheartening to hear some of the things Russia has said about the ISS program. I wish that international standards could be reached so that such programs could continue regardless of what sort of conflict is going on geopolitically. 

### Weekly Blog

This week I was able to finish connecting our API to both our database and the external API. We decided for now to stick with the external API as our main source of truth for whether a URL is malicious or not, however this is going to be a problem in the future. I think the best way will likely involve using a combination of the external API, a list of known malicious domains, a list of known safe domains (e.g. Alexa top 10000), and a rudimentary algorithm to attempt to detect malicious information. None of this is coded yet, I have just been planning the best way to go about getting our API usage as low as possible without sacrificing security.

