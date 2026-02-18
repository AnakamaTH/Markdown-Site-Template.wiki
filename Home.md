# How to Use the Markdown Site Template 
This "Wiki" is gonna teach you how to use the Markdown Site Template.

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
"A permalink or permanent link is the address (URL) of a web page." so basically, if you want your site to be at `yoursite.com/page` then your permalink shold be `page.html`

## Layout
Layouts are templates that wrap around your content. They allow you to have the source code for your template in one place so you don’t have to repeat things like your navigation and footer on every page.

Layouts live in the `_layouts` directory. The convention is to have a base template called `default.html` and have other layouts [inherit](https://jekyllrb.com/docs/layouts/#inheritance) from this as needed.

[_Source: Jekyll_](https://jekyllrb.com/docs/layouts/)