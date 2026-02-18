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