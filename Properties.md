# Properties

## Channel (`_config.yml`)

### RSS 2.0

#### Required

- title
- link
- description

#### Optional

- language
- copyright
- managingEditor
- webMaster
- ~~pubDate~~
- lastBuildDate
- category *(Reommended to use the iTunes categoryes)*
- generator
- docs
- ~~cloud~~
- ~~ttl *(In minutes)*~~
- image
- ~~rating~~
- ~~textInput~~
- ~~skipHours~~
- ~~skipDays~~

### iTunes

- itunes:type
- - description
- itunes:subtitle
- - itunes:summary
- - title
- - copyright
- itunes:author
- itunes:block
- - itunes:category
- itunes:complete
- itunes:explicit
- - itunes:image
- itunes:new-feed-url
- itunes:author
- - language
- - link

## Item

### RSS2.0

All elements of an item are optional, however at least one of title or description must be present.

- title
- link
- description
- author
- category
- ~~comments~~
- enclosure
- guid
- pubDate
- ~~source~~

### iTunes

- content:encoded
- - description
- itunes:subtitle
- itunes:summary
- itunes:title
- - enclosure
- - guid
- itunes:author
- itunes:block
- itunes:duration
- itunes:episode
- itunes:episodeType
- itunes:explicit
- itunes:image
- itunes:isClosedCaptioned
- itunes:season
- - link
- - pubDate
