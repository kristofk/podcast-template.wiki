## Properties stored in `_config.yml`

These are all the properties defined in the config file. All these properties describe the podcast. Every episode also has its own properties too.

There are properties that are required for the podcast to be functional. There are optional properties too that are technically not required but some of theme are still strongly recommended. This is indicated for each property.

The itunes properties are all optional but it is a requirement if you want to have the chance to be featured on Apple podcast. or if you want your podcast to appear nicely in players.

### `title`
**Necessity**: required

The name of the podcast.

### `desctiption`
**Necessity**: required

The short description of the podcast explaining what it is about for listeners and potencial listeners.

### `language`
**Necessity**: optional

The language of the podcast and the website.

### `managingEditorName`
**Necessity**: optional

The name of the person responsible for the editorial content.

### `managingEditorEmail`
**Necessity**: optional

The contact email of the managing editor.

### `webMasterName`
**Necessity**: optional

The name of the person responsible for technical issues.

### `webMasterEmail`
**Necessity**: optional

The contact email of the web master.

### `category`
**Necessity**: optional, recommended<br>
**Options**: Recommended to select from the [iTunes categories](https://help.apple.com/itc/podcasts_connect/#/itc9267a2f12).

The category of the content. If you don't choose from the iTunes categories then you need to fill out the `ituens:category` property.

### `itunesType`
**Necessity**: optional, recommended<br>
**Default value**: `episodic`<br>
**Options**: `episodic` / `serial`

**Episodic**: Specify episodic for stand-alone episodes or when you want your episodes presented and recommended newest-to-oldest. This option also supports seasons, with the newest episode at the top. For new subscribers, Apple Podcasts adds the newest, most recent episode in their Library.<br> **Serial**: Specify serial when you want your episodes presented and recommended oldest-to-newest. This option supports narratives, storytelling, thematic, and multiple seasons. For new subscribers, Apple Podcasts adds the first episode to their Library, or the entire current season if using seasons.

### `iTunesSubtitle`
**Necessity**: optional, recommended<br>

A single line sentence about your podcast. A tag line is great here.

### `itunesSummary`
**Necessity**: optional, recommended

Short description describing and summarizing the podcast. Max: 4000 characters.

### `itunesAuthor`
**Necessity**: optional, recommended

The host(s) of the podcast.

### `itunesBlock`
**Necessity**: optional<br>
**Default value**: `No`<br>
**Options**: `Yes`. Specifying anything else has no effect.

`Yes` prevents the entire podcast to appear in iTunes.

### `itunesCategory`
**Necessity**: optional<br>
**Default value**: Value specified in `category`.<br>
**Options**: Select from [iTunes categories](https://help.apple.com/itc/podcasts_connect/#/itc9267a2f12). 

If the value you specified in `category` isn't from the iTunes category list or isn't compatible with it then you must specify an iTunes category here.

### `itunesComplete`
**Necessity**: optional<br>
**Default value**: Empty, not included in the feed.
**Options**: `Yes`.

`Yes` indicates that the podcast has ended and no new episodes will be posted.<br>
Any other value than `yes` will have no effect.

### `itunesExplicit`
**Necessity**: optional, recommended
**Options**: `yes | explicit | true` / `no | clean | false`

This property speaks for itself. Does the podcast contain explicit content.

### `ituneImage`
**Necessity**: optional, recommended

Artwork must be a minimum size of 1400 x 1400 pixels and a maximum size of 3000 x 3000 pixels, in JPEG or PNG format, 72 dpi, with appropriate file extensions (.jpg, .png), and in the RGB colorspace. These requirements are different from the standard RSS image tag specifications.

### `itunesNewFeedUrl`
**Necessity**: optional

If you change to url to your feed then specify the new URL here. You should keep the old feed alive for as long as you can or until you migrated all your listeners.<br>
This tag is not visible to the listeners, it only communicates to iTunes.

### `itunesOwnerName`
**Necessity**: Optional

The itunes owner is only for administrative purposes with apple. Enter who should Apple contact regarding the podcast.

### `itunesOwnerEmail`
**Necessity**: Optional

The itunes owner is only for administrative purposes with apple. Enter who should Apple contact regarding the podcast.