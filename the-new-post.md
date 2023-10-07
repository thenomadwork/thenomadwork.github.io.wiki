To include a new spot into the repository, you create a new Markdown file of type _post_ and add it into the repository. 

# 1. file naming

## 1.1 name prefix

The filename begins with a date in the format "YYYY-MM-DD," which represents the year, month, and day when you last visited the spot. More or less. The date will indicate where the name of the spot will be located on the homepage. 

## 1.2. separator

After the date, a hyphen ("-") is used. This separator is used to distinguish the date from the rest of the filename.

## 1.3. title

Following the separator, there's a brief, descriptive title for the spot. I recommend keeping it to three words that best describe the name name of the spot you would like to share. 

## 1.4 extension

The filename ends with an extension, which specifies the file type and format. In this case, ".md" stands for Markdown. Please make sure this is the file extension of your file.

# 2. contents

The contents of the Markdown file are nothing more than the "front matter", the meta data section of a Markdown file. This information is used to provide metadata that can be used by Jekyll to generate the posts content.

## 2.1 metadata structure

```yaml

---
layout: 
title: 
city: 
country: 
continent: 
ig_handle: 
tags: [ ] 
location_type: 
location_embed:    
speed_embed: 
contributor_gh_username: 
contributor_ig_handle: 
---

```

## 2.1 attributes

| key | type | description |
|---|---|---|
| layout | required | The role played by the file when rendering. In this case, always have _post_|
| title | required | The name of the spot you would like to share. This name will be displayed in the homepage |
| city | optional | Name of city where the spot is located |
| country | optional | Name of country where the spot is located |
| continent | optional | Name of continent where the spot is located |
| ig_hangle | optional | The Instagram handle of the spot your are sharing. This will be used in the caption if you share a photo the the spot|
| tags | optional | A list of words that describe the spot and that may help others finding it in the internal search tool | 
| location_type | required | The type of spot you are sharing. These are the options: *rentals*, *coworking*, *cafe*, *coliving* and *library* | 
| location_embed | required | The Google Maps (or similar) `<iframe>` to embed the location of the spot | 
| speed_embed | optional | The Speedtest.net (or similar) `<iframe>` to embed the results of an internet speed test done at the spot |
| contributor_gh_username | optional | Ýour github username, to give you credit for the contribution on the site's post |
| contributor_ig_handle | optional | Ýour Instagram handle, to give you credit for the contribution on the Instagram post if you share a picture  |

# 3. location

All Markdown files of type _post_ go into the `_posts` [folder](https://github.com/thenomadwork/thenomadwork.github.io/tree/main/_posts).

Seen from your local copy of the repository, using VS Code:

![image](https://github.com/thenomadwork/thenomadwork.github.io/assets/108949175/0319a753-2e58-41f7-b756-610ea155f278)

