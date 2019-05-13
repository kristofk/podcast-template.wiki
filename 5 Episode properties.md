This is a collection of the properties that can be specified for each episode in the podcast.

## Porperties

- [title](#title) ![required](badges/necessity-required.svg) ![optional](badges/necessity-optional.svg)
- [link](#link) ![discouraged](badges/necessity-discouraged.svg) ![default value](badges/default-value.svg) ![syntax](badges/syntax-enforced.svg)
- [description](#description) ![required](badges/necessity-required.svg) ![optional](badges/necessity-optional.svg)
- [author](#author) ![optional](badges/necessity-optional.svg) ![default value](badges/default-value.svg) ![syntax](badges/syntax-enforced.svg)
- [category](#category) ![optional](badges/necessity-optional.svg) ![default value](badges/default-value.svg)
    - [categoryDomain](#categorydomain)
- [comments](#comments) ![optional](badges/necessity-optional.svg)
- [enclosure](#enclosure)
    - [enclosureUrl](#enclosureurl) ![required](badges/necessity-required.svg)
    - [enclosureLength](#enclosurelength) ![required](badges/necessity-required.svg) ![syntax](badges/syntax-enforced.svg)
    - [enclosureType](#enclosuretype) ![optional](badges/necessity-optional.svg) ![default value](badges/default-value.svg) ![syntax](badges/syntax-enforced.svg)
- [guid](#guid) ![discouraged](badges/necessity-discouraged.svg) ![default value](badges/default-value.svg)
- [guidIsPermalink](#guidispermalink) ![discouraged](badges/necessity-discouraged.svg) ![default value](badges/default-value.svg) ![syntax](badges/syntax-enforced.svg)
- [pubDate](#pubdate) ![recommended](badges/necessity-recommended.svg) ![default value](badges/default-value.svg) ![syntax](badges/syntax-enforced.svg)
- [source](#source)
    - [sourceUrl](#sourceurl) ![optional](badges/necessity-optional.svg)
    - [sourceTitle](#sourcetitle) ![optional](badges/necessity-optional.svg)
- [itunesTitle](#ituenstitle)![discouraged](badges/necessity-discouraged.svg) ![required](badges/necessity-required.svg)
- [itunesDuration](#itunesduration) ![recommended](badges/necessity-recommended.svg) ![syntax](badges/syntax-enforced.svg)
- [itunesImage](#itunesimage) ![discouraged](badges/necessity-discouraged.svg) ![required](badges/necessity-required.svg) ![default value](badges/default-value.svg) ![syntax](badges/syntax-enforced.svg)
- [itunesExplicit](#itunesexplicit) ![optional](badges/necessity-optional.svg) ![default value](badges/default-value.svg) ![syntax](badges/syntax-enforced.svg)
- [itunesEpisode](#itunesepisode) ![optional](badges/necessity-optional.svg)
- [itunesSeason](#itunesseason) ![optional](badges/necessity-optional.svg)
- [itunesEpisodeType](#itunesepisodetype) ![optional](badges/necessity-optional.svg) ![default value](badges/default-value.svg) ![syntax](badges/syntax-enforced.svg)
- [itunesBlock](#itunesblock) ![optional](badges/necessity-optional.svg) ![syntax](badges/syntax-enforced.svg)

## Details of the properties

### title

![required](badges/necessity-required.svg) ![optional](badges/necessity-optional.svg)

**Necessity:** required / optional (All elements of an item are optional, however at least one of title or description must be present.)

**Authority:** RSS Advisory Board

> The title of the item. **/RSS Advisory Board/**

### link

![discouraged](badges/necessity-discouraged.svg) ![default value](badges/default-value.svg) ![syntax](badges/syntax-enforced.svg)

**Necessity:** discouraged

**Default value:** the link of this post

**Syntax:** Full URL

**Authority:** RSS Advisory Board

> The URL of the item. **/RSS Advisory Board/**

> An episode link URL.
>
> This is used when an episode has a corresponding webpage.
> **/Apple/**

### description

![required](badges/necessity-required.svg) ![recommended](badges/necessity-recommended.svg)

**Necessity:** required / optional (All elements of an item are optional, however at least one of title or description must be present.)

**Default value:** IMPORTANT: This property is the body of the posts. If you want the body of the post to differ from the description property, then you can specify this value in the header.

**Authority:** RSS Advisory Board, Apple

> The item synopsis. **/RSS Advisory Board/**

> An episode description.
>
> `description` is text containing one or more sentences describing your episode to potential listeners. You can specify up to 4000 characters. You can use rich text formatting and some HTML (\<p>, \<ol>, \<ul>, \<li>, \<a>) if wrapped in the \<CDATA> tag.
> **/Apple/**

> You can use ritch text formatting, simple markdown and HTML formatting specified by Apple as the contents are encoded. **/Podcast-template/**

### author

![optional](badges/necessity-optional.svg) ![default value](badges/default-value.svg) ![syntax](badges/syntax-enforced.svg)

**Default value:** Value of `site.email` and `site.title`.

**Syntax:** `[email of the podcast] ([name of the podcast])`

**Authority:** RSS Advisory Board

> Email address of the author of the item.
>
> It's the email address of the author of the item. For newspapers and magazines syndicating via RSS, the author is the person who wrote the article that the <item> describes. For collaborative weblogs, the author of the item might be different from the managing editor or webmaster. For a weblog authored by a single individual it would make sense to omit the <author> element.
> **/RSS Advisory Board/**

### category

![discouraged](badges/necessity-discouraged.svg) ![default value](badges/default-value.svg)

**Default value:** The value of the `categroy` property for the Podcast.

**Options:** It is recommended to choose from the [iTunes categories](https://help.apple.com/itc/podcasts_connect/#/itc9267a2f12).

**Authority:** RSS Advisory Board

> Includes the item in one or more categories. **/RSS Advisory Board/**
>

### comments

![optional](badges/necessity-optional.svg)

**Authority:** RSS Advisory Board

> URL of a page for comments relating to the item. **/RSS Advisory Board/**

### enclosure

> Describes a media object that is attached to the item. **/RSS Advisory Board/**

> The episode content, file size, and file type information.
>
> The <enclosure> tag has three attributes: URL, length, and type.
> **/Apple/**

> This is property that may appear in the feed but you cannot edit it directly. It is made up of three other properties: `enclosureUrl`, `enclosureLength` and `enclosureType`. If all three of the afformentioned properties are defined then this property will appear in the feed.

### enclosureUrl

![required](badges/necessity-required.svg)

**Authority:** RSS Advisory Board, Apple

> The URL attribute points to your podcast media file. The file extension specified within the URL attribute determines whether or not content appears in the podcast directory. Supported file formats include M4A, MP3, MOV, MP4, M4V, and PDF. **/Apple/**

### enclosureLength

![required](badges/necessity-required.svg) ![syntax](badges/syntax-enforced.svg)

**Syntax:** The size of the file in bytes.

**Authority:** RSS Advisory Board, Apple

> The length attribute is the file size in bytes. You can find this information in the properties of your podcast file (on a Mac, choose File > Get Info and refer to the size field). **/Apple/**

### enclosureType

![optional](badges/necessity-optional.svg) ![default value](badges/default-value.svg) ![syntax](badges/syntax-enforced.svg)

**Default value:** `audio/mpeg` (aka. mp3)

**Options:** `audio/x-m4a`, `audio/mpeg`, `video/quicktime`, `video/mp4`, `video/x-m4v` and `application/pdf`

**Authority:** RSS Advisory Board, Apple

> The type attribute provides the correct category for the type of file you are using. The type values for the supported file formats are: audio/x-m4a, audio/mpeg, video/quicktime, video/mp4, video/x-m4v, and application/pdf. **/Apple/**

### guid

![discouraged](badges/necessity-discouraged.svg) ![default value](badges/default-value.svg)

**Default value:** The URL of this post.

**Authority:** RSS Advisory Board, Apple

> A string that uniquely identifies the item. **/RSS Advisory Board/**

> The episode’s globally unique identifier ([GUID](https://cyber.harvard.edu/rss/rss.html#ltguidgtSubelementOfLtitemgt)).
>
> It is very important that each episode have a unique GUID and that it never changes, even if an episode’s metadata, like title or enclosure URL, do change.
>
> [Globally unique identifiers (GUID)](https://help.apple.com/itc/podcasts_connect/#/itc5e66a7048) are case-sensitive strings. If a GUID is not provided an episode’s enclosure URL will be used instead. If a GUID is not provided, make sure that an episode’s enclosure URL is unique and never changes.
>
> Failing to comply with these guidelines may result in duplicate episodes being shown to listeners, inaccurate data in [Podcast Analytics](https://help.apple.com/itc/podcastsanalytics/), and can cause issues with your podcasts’s listing and chart placement in Apple Podcasts.
> **/Apple/**

> There is another part to this property: the `guidIsPermalink` property that is optional.

### guidIsPermalink

![optional](badges/necessity-optional.svg) ![default value](badges/default-value.svg) ![syntax](badges/syntax-enforced.svg)

**Options:** `true`

**Authority:** RSS Advisory Board

> If you specify this property as `true` then RSS readers may use it as a link to the episode. This property doesn't effect whether `guid` appears in the feed or not. **/Podcast-template/**

### pubDate

![recommended](badges/necessity-recommended.svg) ![default value](badges/default-value.svg) ![syntax](badges/syntax-enforced.svg)

**Default value:** The date that appears in the name of the file.

**Syntax:** [RFC2822](http://www.faqs.org/rfcs/rfc2822.html) - 3.3. Date and Time Specification e.g. `Wed, 15 Jun 2019 19:00:00 GMT`

**Authority:** RSS Advisory Board, Apple

> Its value is a date, indicating when the item was published. If it's a date in the future, aggregators may choose to not display the item until that date. **/RSS Advisory Board/**

> The date and time when an episode was released. **/Apple/**

### source

This property is a property that may appear in the feed but you cannot directly edit it. This property is made up of 2 other properties: `sourceURl` and `sourceTitle`. If both of those properties are defined then this property will appear in the feed.

> The purpose of this element is to propagate credit for links, to publicize the sources of news items. **/RSS Advisory Board/**

### sourceUrl

![optional](badges/necessity-optional.svg)

**Authority:** RSS Advisory Board

> The URL to the source RSS feed. **/Podcast-template/**

### sourceTitle

![optional](badges/necessity-optional.svg)

**Authority:** RSS Advisory Board

> The name of where the episode come from. **/Podcast-template/**

### itunesTitle

![discouraged](badges/necessity-discouraged.svg) ![required](badges/necessity-required.svg)

**Necessity:** If the title property is empty then you must add a value to this property.

**Default value:** The value of the `title` property.

**Authority:** Apple

> An episode title.
>
> `title` is a string containing a clear, concise name for your episode.
>
> For Apple Podcasts, don’t specify the episode number or season number in this tag. Instead, specify those details in the appropriate tags ( `<itunes:episode>`, `<itunes:season>`). Also, do not repeat the title of your show within your episode title.
>
> Separating episode and season number from the title makes it possible for Apple to easily index and order content from all shows.
>
> You can still specify your raw episode title using the default RSS `<title>` tag, however Apple does not currently use this information.
> **/Apple/**

> If you want the `title` and `ituensProperty` to differ. **/Podcast-template/**

### itunesDuration

![recommended](badges/necessity-recommended.svg) ![syntax](badges/syntax-enforced.svg)

**Syntax:** The duration of the episode in seconds.

**Authority:** Apple

> The duration of an episode.
>
> Different duration formats are accepted however it is recommended to convert the length of the episode into seconds.
> **/Apple/**

### itunesImage

![discouraged](badges/necessity-discouraged.svg) ![required](badges/necessity-required.svg) ![default value](badges/default-value.svg) ![syntax](badges/syntax-enforced.svg)

**Necessity:** If the `itunesImage` or `imageUrl` property isn't filled for the cahnnel then  you must fill this.

**Default value:** The value of `itunesImage` in the channel properties.

**Syntax:** Full URL.

**Authority:** Apple

> The episode artwork.
>
> You should use this tag when you have a high quality, episode-specific image you would like listeners to see.
>
> Specify your episode artwork using the <a href> attribute in the <itunes:image> tag.
>
> Depending on their device, listeners see your episode artwork in varying sizes. Therefore, make sure your design is effective at both its original size and at thumbnail size. You should include a title, brand, or source name as part of your episode artwork. To avoid technical issues when you update your episode artwork, be sure to:
>
> Change the artwork file name and URL at the same time
>
> Verify the web server hosting your artwork allows HTTP head requests
>
> Artwork must be a minimum size of 1400 x 1400 pixels and a maximum size of 3000 x 3000 pixels, in JPEG or PNG format, 72 dpi, with appropriate file extensions (.jpg, .png), and in the RGB colorspace. These requirements are different from the standard RSS image tag specifications.
>
> Make sure the file type in the URL matches the actual file type of the image file.
> **/Apple/**

### itunesExplicit

![recommended](badges/necessity-recommended.svg) ![syntax](badges/syntax-enforced.svg)

**Default value:** The `itunesExplicit` property for the channel.

**Options:** `true` or `false`

**Authority:** Apple

> The episode parental advisory information.
>
> Where the explicit value can be one of the following:
>
> true. If you specify true, indicating the presence of explicit content, Apple Podcasts displays an [Explicit](https://help.apple.com/itc/podcasts_connect/#/itcfafb6d665) parental advisory graphic for your episode.
>
> Episodes containing explicit material aren’t available in some Apple Podcasts territories.
>
> false. If you specify false, indicating that the episode does not contain explicit language or adult content, Apple Podcasts displays a [Clean](https://help.apple.com/itc/podcasts_connect/#/itcb343e8058) parental advisory graphic for your episode.
> **/Apple/**

### itunesEpisode

![optional](badges/necessity-optional.svg)

**Authority:** Apple

> An episode number.
>
> If all your episodes have numbers and you would like them to be ordered based on them use this tag for each one.
>
> Episode numbers are optional for <itunes:type> episodic shows, but are mandatory for serial shows.
>
> Where episode is a non-zero integer (1, 2, 3, etc.) representing your episode number.
> **/Apple/**

> You can skip this property if you don't want to indicate episode numbers. **/Podcast-template/**

### itunesSeason

![optional](badges/necessity-optional.svg)

**Authority:** Apple

> The episode season number.
>
> If an episode is within a season use this tag.
>
> Where season is a non-zero integer (1, 2, 3, etc.) representing your season number.
>
> To allow the season feature for shows containing a single season, if only one season exists in the RSS feed, Apple Podcasts doesn’t display a season number. When you add a second season to the RSS feed, Apple Podcasts displays the season numbers.
> **/Apple/**

> You can skip this property if you don't want to indicate seasons numbers. **/Podcast-template/**

### itunesEpisodeType

![optional](badges/necessity-optional.svg) ![default value](badges/default-value.svg) ![syntax](badges/syntax-enforced.svg)

**Default value:** `full`

**Options:** `full` or `trailer` or `bonus`

**Authority:** Apple

> The episode type.
>
> If an episode is a trailer or bonus content, use this tag.
>
> Where the episodeType value can be one of the following:
>
> - full (default). Specify full when you are submitting the complete content of your [show](https://help.apple.com/itc/podcasts_connect/#/itca5dea085b).
>
> - trailer. Specify trailer when you are submitting a short, promotional piece of content that represents a preview of your current show.
>
> - bonus. Specify bonus when you are submitting extra content for your show (for example, behind the scenes information or interviews with the cast) or cross-promotional content for another show.
>
> The rules for using trailer and bonus tags depend on whether the <itunes:season> and <itunes:episode> tags have values:
>
> **trailer:**
>
> - No season or episode number: a show trailer
>
> - A season number and no episode number: a season trailer. (Note: an episode trailer should have a different <guid> than the actual episode)
>
> - Episode number and optionally a season number: an  episode trailer/teaser, later replaced with the actual episode
>
> **bonus:**
>
> - No season or episode number: a show bonus
>
> - A season number: a season bonus
>
> - Episode number and optionally a season number: a bonus episode related to a specific episode

### itunesBlock

![optional](badges/necessity-optional.svg) ![syntax](badges/syntax-enforced.svg)

**Options:** `Yes`

**Authority:** Apple

> The episode show or hide status.
>
> If you want an episode removed from the Apple directory, use this tag.
>
> Specifying the <itunes:block> tag with a Yes value prevents that episode from appearing in Apple Podcasts.
>
> For example, you might want to block a specific episode if you know that its content would otherwise cause the entire podcast to be removed from Apple Podcasts.
>
> Specifying any value other than Yes has no effect.
> **/Apple/**

> This property will only have effect if yo specify `Yes`. Otherwise you can define anything else or leave it empty. **/Podcast-template/**
