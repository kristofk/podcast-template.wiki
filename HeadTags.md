# Channes tags in the feed

The documentation for the RSS 2.0 standard can be found [here](https://cyber.harvard.edu/rss/rss.html) and documentations for the iTunes tags can be found [here](https://help.apple.com/itc/podcasts_connect/#/itcb54353390).

The items that have ~~strike through~~ styling are not included in the feed.

Tag | Standard | Necessity | Declaration | Desctiption
| - | - | - | - | -
title | RSS, iTunes | required | `<title>[…]<\title>` | The title of the podcast.
link | RSS, iTunes | required | `<link>[…]</link>` | The link to the root of the website.
description | RSS, iTunes | required | `<description>[…]</decstioption>` | The desctiption of the podcast, so that users can quickly know what it is about.
language | RSS, iTunes | optional | `<language>[…]</language>` | The language of the website and the content.
copyright | RSS, iTunes | optional | `<copyright>[…]</copyright>` | A reminder that the rights of the content in the feed belong to someone.
managingEditor | RSS | optional | `<managingEditor>[…]</managingEditor>` | Name and email address for the person responsible for editorial content.
webMaster | RSS | optional | `<webMaster>[…]</webMaster>` | Name and email address for the person responsible for technical issues.
lastBuildDate | RSS | optional | `<lastBuildDate>[…]</lastBuildDate>` | The date when the current version of this feed was generated.
category | RSS | optional | `<category>[…]</category>` | The category of the podcast. Make this compliant with the iTunes categories.
generator | RSS | optional | `<generator>[…]</generator>` | The software used to generate the RSS feed.
docs | RSS | optional | `<docs>[…]</docs>` | The documentation referenced during the making of the feed.
~~cloud~~ | RSS | optional |  |
~~ttl~~ | RSS | optional | |
image | RSS | optional | `<image>`<br>`<url>[…]</url>`<br>`<title>[…]</title>`<br>`<link>[…]</link>`<br>`</image>` | The artwork/ cover of the podcast.
~~rating~~ | RSS | optional | | 
~~textInput~~ | RSS | optional | | 
~~skipHours~~ | RSS | optional | | 
~~skipDays~~ | RSS | optional | |
itunes:type | iTunes | optional | `<itunes:type>[…]</itunes:type>` | ["episodic"/"serial"]
itunes:subtitle | iTunes | optional | `<itunes:subtitle>[…]</itunes:subtitle>` | A descriptive sentence about the podcast.
itunes:summary | iTunes | optional | `<itunes:summary>[…]</itunes:summary>` |  A short 1 sentence long summary for your podcast.
itunes:author | iTunes | optional | `<itunes:author>[…]</itunes:author>` | The author of the podcast. This is usually the podcast itself. 
itunes:block | iTunes | optional | `<itunes:block>[…]</itunes:block>` | ["yes"/"no"] Indicates wether the podcast should be listed in the iTunes catalog.
itunes:category | iTunes | optional | `<itunes:category>[…]</itunes:category>` | The same as the standard category.
itunes:complete | iTunes | optional | `<itunes:complete>[…]</itunes:complete>` | ["yes"/"no"] Indicates wether or not the podcast has concluded and isn't going to post any more episodes.
itunes:explicit | iTunes | optional | `<iTunes:explicit>[…]</itunes:explicit>` | Indicates if the podcast has explicit content.
itunes:image | iTunes | optional | `<itunes:image href="[…]"/>` | The artwork of the podcast. The same as in the standard image.
itunes:new-feed-url | iTunes | optional | `<itunes:new-feed-url>[…]</itunes:new-feed-url>` | If the podcast feed changed to a new location then provide the new link here.
itunes:owner | iTunes | optional | `<itunes:owner>`<br>`<itunes:name>[…]</itunes:name>`<br>`<itunes:email>[…]</itunes:email>`<br>`</itunes:owner>` | The name and contat informating for possible communication from Apple.

