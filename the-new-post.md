To include a new spot into the repository, all you have to do is to create a new post mark down file and add it into the repository. 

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
| title | required | the role played by the file when rendering. In this case, always have _post_|




