## Properties stored in `_config.yml`

```sh
title: # [REQUIRED] The title of the Podcast
# URL related stuff
description: # [REQUIRED] Short description or tagline of the podcast.
language: # [OPTIONAL] The language of the podcast and website.

managingEditorName: # [OPTIONAL] Name of the person responsibel for editorial content.
managingEditorEmail: # [OPTIONAL] Contact email of the managing editor.

webMasterName: # [OPTIONAL] Name of the person responsible for technical issues.
webMasterEmail: # [OPTIONAL] Contact email of the web master.

category: # [OPTIONAL, RECOMMENDED] The category of the podcast. Select one from the iTunes supported categories.

itunesType: # [OPTIONAL, RECOMMENDED] ["episodic"/"serial"] Further information in itunes documentation.
itunesSubtitle: # [OPTIONAL, RECOMMENDED] A single sentence about the podcast. For example the tag line.
itunesSummary: # [OPTIONAL] The default value is the desctiption. If you want to override the desctiption when it comes to iTunes then you can do it here.
itunesAuthor: # [OPTIONAL, RECOMMENDED] The hosts of the podcast.
itunesBlock: # [OPTIONAL] ["yes"/"no"] Indicate wether the podcast should be blocked on iTunes. The default value is no. If you DON'T want your podcast to appear on iTunes then override this value with "no".
itunesCategory: # [OPTIONAL] This has to be compatible with the categories specified by iTunes. The default value is the category. If the previosluy specified category isn't compatible with iTunes then you can override it here.
itunesComplete: # [OPTIONAL] If the podcast is discontinued and 

```

The following table containes all the properties that you can specify in the `_config.yml`.

**Name**: The name of the propery

**Necessity**: Is the property required ro optional and is it recommended to fill out.

**Default value**: Some properties have a default value if nothing is specified. This can be overridenm by simply specifying something else.

**Options**: Some properties cannot take any value. This list specifies the finite list of values that a property can take.

**Desctiption**: What a property means and does.

Name | Necessity | Default value | Options | Description
| - | - | - | - | -
 title | required | - | - | The name of the podcast.
 desctiption| required | - | - | The short description of the podcast explaining what it is about for listeners and potencial listeners.
 language | optional | - | - | The language of the podcast and the website.
 managingEditorName | optional | - | - | The name of the person responsible for the editorial content.
 managingEditorEmail | optional | - | - | The contact email of the managing editor.
 webMasterName | optional | - | - | The name of the person responsible for technical issues.
 webMasterEmail| optional | - | - | The contact email of the web master.
 category | optional, recommended | - | It is recommended to select from the [iTunes categories](https://help.apple.com/itc/podcasts_connect/#/itc9267a2f12). | The category of the content. If you don't choose from the iTunes categories then you need to fill out the `ituens:category` property.
 itunesType | optional, recommended | `episodic`  | `episodic` / `serial` | **Episodic**: Specify episodic for stand-alone episodes or when you want your episodes presented and recommended newest-to-oldest. This option also supports seasons, with the newest episode at the top. For new subscribers, Apple Podcasts adds the newest, most recent episode in their Library. **Serial**: Specify serial when you want your episodes presented and recommended oldest-to-newest. This option supports narratives, storytelling, thematic, and multiple seasons. For new subscribers, Apple Podcasts adds the first episode to their Library, or the entire current season if using seasons.
 iTunesSubtitle | optional, recommended | - | - | A single line sentence about your podcast. A tag line is great here.

### `title`
---
**Required.**

The name of the podcast.

### `desctiption`
---
**Required.**

The short description of the podcast explaining what it is about for listeners and potencial listeners.

### `language`
---
Optional.

The language of the podcast and the website.

### `managingEditorName`
---
Optional.

The name of the person responsible for the editorial content.

### `managingEditorEmail`
---
Optional.

The contact email of the managing editor.

### `webMasterName`
---
Optional.

The name of the person responsible for technical issues.

### `webMasterEmail`
---
Optional.

The contact email of the web master.

### `category`
---
Optional, **Recommended.**<br>
Options: Recommended to select from the [iTunes categories](https://help.apple.com/itc/podcasts_connect/#/itc9267a2f12).

The category of the content. If you don't choose from the iTunes categories then you need to fill out the `ituens:category` property.

### `itunesType`
---
Optional, **Recommended.**<br>
Default value: `episodic`<br>
Options: `episodic` / `serial`

**Episodic**: Specify episodic for stand-alone episodes or when you want your episodes presented and recommended newest-to-oldest. This option also supports seasons, with the newest episode at the top. For new subscribers, Apple Podcasts adds the newest, most recent episode in their Library.<br> **Serial**: Specify serial when you want your episodes presented and recommended oldest-to-newest. This option supports narratives, storytelling, thematic, and multiple seasons. For new subscribers, Apple Podcasts adds the first episode to their Library, or the entire current season if using seasons.

### `iTunesSubtitle`
---
Optional, **Recommended.**<br>

### ``

### ``

### ``

### ``

### ``

### ``

### ``

### ``

### ``

### ``

### ``