# Properties for each episode

These properties are inclueded in the header of each post between `---`.

Some of these properties are required in order for the podcast to function properly.

Some properties are optional, so they aren't technically required but some are strongly recommended. This is indicated for each property in this document.

The itunes tags are optional but if you want to have the chance to be featured in Apple Podcasts then you should fill theme out.

```sh
---
# Jekyll properties
layout: post
slug: /1
# RSS 2.0 properties
title: "Welcome to Jekyll!"
description:
author:
comments:
date:   2019-03-07 13:54:00 +0100
# iTunes properties
itunesSubtitle:
itunesSummary:
itunesBlock:
itunesEpisode:
itunesSeason:
itunesEpisodeType:
itunesExplicit:
itunesImage:
# Audio file properties
audioFileLinkType:
audioFile: /audio-files/1-welcome-to-cmdswift.mp3
duration: 19:33
length: 1173
---
```

## Jekyll properties

### `layout`
**Necessity**: required<br>
**Options**: `post` / technically there are other options but they are not relevant for podcast episodes

If you want the episode to appear on the website and the feed then make sure to include this property.

### `slug`
**Necessity**: optional

The link to each episode is `/episodes/<episode-title>`. If a slug is specified then the url is `/episodes/<slug>`. A good option for the slug is the episode number.

## RSS2.0 Properties

### `title`
**Necessity**: At least the title or the description must be populated. It is recommended you fill out both.

The title of the episode.

### `description`
**Necessity**: At least the title or the description must be populated. It is recommended you fill out both.

A short description of the episoe. This could also be an excerpt of the episode.

### `author`
**Necessity**: Optional<br>
**Default value**: Name of the podcast.

It is a best practice to have the name of the Podcast as the author for the episodes. If you want the host(s) to appear or completly different authors then you can specify here.

### `comments`
**Necessity**: Optional

If you have a place to direct people to leave comments then specify it here.

### `date`
**Necessity**: required

The date of the publication.

## iTunes Properties

### `itunesSubtitle`
**Necessity**: optional

A single descriptive sentence about the episode. It is going to appear under the title.

### `itunesSummary`
**Necessity**: optional

One or more descriptive sentences summarizing your episode for potential listeners. You can specify up to 4000 characters.

### `itunesBlock`
**Necessity**: optional<br>
**Options**: `Yes`

If you want an individual episode not to appear in iTunes then you can set this property for each episode.

### `itunesEpisode`
**Necessity**: optional

An episode number.<br>
Where episode is a non-zero integer (1, 2, 3, etc.) representing your episode number.<br>
Use this tag to specify the recommended order for episodes within a season.

### `itunesSeason`
**Necessity**: optional

The episode season number.<br>
Where season is a non-zero integer (1, 2, 3, etc.) representing your season number.<br>
To allow the season feature for shows containing a single season, if only one season exists in the RSS feed, Apple Podcasts doesn’t display a season number. When you add a second season to the RSS feed, Apple Podcasts displays the season numbers.

### `itunesEpisodeType`
**Necessity**: optional<br>
**Default value**: `full`<br>
**Options**: `full`/ `trailer`/ `bonus`

**full**: when you are submitting the complete content of your show.<br>
**trailer**: when you are submitting a short, promotional piece of content that represents a preview of your current show.<br>
 **bonus**: when you are submitting extra content for your show (for example, behind the scenes information or interviews with the cast) or cross-promotional content for another show.

### `itunesExplicit`
**Necessity**: optional<br>
**Options**: `yes | explicit | true` / `no | clean | false`

If the episode differs from the rest of the episodes in terms of explicit content then you can specify explicit for this individual episode.

### `itunesImage`
**Necessity**: optional

The episode artwork.<br>
Artwork must be a minimum size of 1400 x 1400 pixels and a maximum size of 3000 x 3000 pixels, in JPEG or PNG format, 72 dpi, with appropriate file extensions (.jpg, .png), and in the RGB colorspace. These requirements are different from the standard RSS image tag specifications.

## Audio file properties

### `audioFileLinkType`
**Necessity**: optional<br>
**Default value**: `relative`<br>
**Options**: `relative` / `absolute`

This specifies, what kind of link you put into the next property: `audioFile`.

**Relative** means that the link is relative to the root directory of this website.<br>
**Absolute** means that you provide a full link. If you are referring to an external source then this is the way to go.

### `audioFile`
**Necessity**: required

The link to your audio file. The file has to be `.mp3`.

### `duration`
**Necessity**: required

The lengt of the epidoe as `hh:mm:ss`.

### `length`
**Necessity**: required

The length of the episode in seconds.

---
# Properties for RSS 2.0

- title
- ~~link~~ automatic
- description
- author
- ~~category~~ site category
- comments
- ~~enclosure~~ > audioFile
- ~~guid~~ automatic
- pubDate > date
- ~~source~~ not relevant


# Properties for itunes

- ~~content:encoded~~ doesn't regard the user
- ~~description~~ rss2.0
- subtitle
- summary
- ~~title~~ rss2.0
- ~~enclosure~~ rss2.0
- ~~guid~~ rss2.0
- ~~author~~ rss2.0
- block
- duration > audiofile
- episode
- type
- explicit
- image
- ~~isClosedCaptioned~~ videos not supported
- season
- ~~link~~ rss2.0
- ~~pubDate~~ rss2.0

Jekyll
- layout
- slug

RSS2.0
- title
- description
- author (site.title)
- comments
- date

iTunes
- subtitle
- summary
- block (site.block)
- episodeNumber
- type (full)
- explicit (site.explicit)
- image (site.image)
- seasonNum

Audio file
- auidioFile
- lengt
- duration
