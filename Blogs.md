## Week 1 & 2

Missed these weeks. Wasn't aware at this point and Prof. Turner said we could skip, I believe. However, as a recap, at this point we had not worked much on code yet and mainly worked on branding, presentation, high-level planning, etc.

## Week 3

I spent this week working on researching how Safari browser extensions are made. On the positive side, it looks like Apple has a conversion process for converting extensions from different browser standards. On the negative side, they need to be converted in the first place, and they're converted within XCode. XCode can only be ran on MacOS systems, but fortunately I am the sole teammate with a Mac. I will likely be spending some time developing proper tooling to convert our extension for Apple-based systems. It does look like GitHub has MacOS-based Action runners, so once I have set up the tooling, it will hopefully be possible to set it up with an action for auto-build and deployment.

## Week 4

This week I started working on the backend code to connect it to our external API. There was already some basic boilerplate code added, which I modified to better meet our use-case. I also did a bit of reading on different ways we could scan malicious URLs, since our API has an extreme rate limit. There are a few GitHub repositories with large lists of domains which have malicious scripts/content stored on them, which we could likely use in conjunction with our API.