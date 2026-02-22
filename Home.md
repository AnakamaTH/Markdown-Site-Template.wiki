# How to Use the Markdown Site Template 
This "Wiki" is gonna teach you how to use the Markdown Site Template.
***
## Creating a New Page
To create a new page, you need to create a new markdown (.MD) file with the following parameters included at the top of the file:

```
---
permalink: /page.html
layout: default
favicon: assets/favicon.png
description: "Description."
title: "My Site"
copyright: "CC0 1.0 Universal"
---
Your text goes here.
```
### Permalink
"A permalink or permanent link is the address (URL) of a web page." so basically, if you want your site to be at `yoursite.com/page`, then your permalink shold be `page.html`

## Layout
Layouts are templates that wrap around your content. They allow you to have the source code for your template in one place so you don’t have to repeat things like your navigation and footer on every page.
> \[!NOTE]
>
> [Source: **Jekyll**](https://jekyllrb.com/docs/layouts/)
>

So basically, the layout is your actual page. This template has a very simple but customizable layout built-in. You can change it on the `_layouts\default.html` directory.

## Using it for your Blog
The site-type in the metadata of the default layout is already set to article. 
But if you wanna use this template for your blog, create pages in the `_posts` folder with the date at the start of the file name. (Example: 2026-2-18-test.md). Also make sure to set your layout to "blog".