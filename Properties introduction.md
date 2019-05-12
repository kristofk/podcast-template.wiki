A podcast is just an RSS feed and the audio files. The RSS feed has to include all the info about the podcast and the episodes, like the title, release date and the location of the audio file. The audio file has to be hosted on a service that supports audio streaming. My host of choice is Cloudinary. **(Maybe a commission)**

The RSS feed includes information (aka. properties) of the Podcast itself (aka. channel) and each episode (aka. item).

The properties for the Podcast can be edited in the `config.yml` file, while the properties of each episode can be modified in the post itself.

### Necessity

Every property can have 1 of 4 necessity levels:
1. **Required**: properties are either required by the RSS Advisory Board for the proper functioning of the feed or by iTunes so that it can pass the review by Apple.
2. **Recommended**: These properties aren't required for the functioning of the feed but are recommended because they are relevant for the podcast. E.g. all the iTunes properties are recommended since only podcasts that have those properties have the chance of getting featured by Apple.
3. **Optional**: Nobody will bet an eye on you if you skip these properties but I had to include theme for my fellow completionists.
4. **Discouraged**: properties are set automatically by this system or have default values that are necessary to change.

*For convenience there the necessity of each property is also signaled with icons:*
- *!: required*
- *+: recommended*
- *-: discouraged*
- *?: optional*

### Default value

Some values have default values:
- `nil` means that the property is not included in the feed if not specified
- the default value can be from a previously defined property. e.g. `ituens:Image`'s default value is from the `image` property

### Options

Some properties can only take a value from a predefined list of options. These options will be listed under the relevant property.

### Description

Properties can have descriptions from:
- RSS Advisory Board **link**
- iTunes **link**
- This documentation (marked as "*podcast-template*")

These are going to marked accordingly.

### Syntax

Some properties can only take values with specific formatting. I mark placeholders as `[some value]`. The placeholders must be replaced by an actual value.

e.g. Here is the syntax for the `managingEditor` property of the channel and what it might look like after replacing the placeholders with real values:

`[email of managing editor] ([name of managing editor])` => ` opensource@kristofk.com (Kristof Kocsis)`

### Authority

Properties in the RSS feed are required by 1 of 3 authorities:
- RSS Advisory Board **link**
- iTunes **link**
- others 3rd parties
