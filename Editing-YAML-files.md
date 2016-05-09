"YAML" supposedly stands for "Yet Another Markup Language" but it is
actually a way of structuring data that is pretty easy for humans to
read and edit.  It arose as a competitor to the awfully verbose and
arcane XML markup.

Open up a `.yml` or `.yaml` file in your code editor. The values are
basically key-value pairs. You'll see indentation in the YAML file
which is very important -- the indentation determines the structure of
the data.

**NEVER USE TABS FOR INDENTATION!! ALWAYS USE SPACES!!**

Most modern editors have a YAML editing mode and will take care of
this automatically, but if you're using something such as Notepad on
Windows (just don't) or nano, or such, you'll need to pay attention to
this for yourself.

For the starter kit, the following items in the `_config.yml` file
should be modified specifically for your course:

``` yaml
title: Your Awesome Class
author: Your Name
description: |
  Your awesome class in all it's glory.
keywords:
  - GDI
  - GDIMpls
  - Girl Develop It
  - Class
  - Awesome

baseurl: "/jekyll-reveal-starter-kit"
```

* `title` **required** - this is the title for your course
* `author` - your name, or whatever you'd care to put for the author,
  this is put in the `meta` tag in the page head
* `description` - this is put into the `meta` tag in the page head
* `keywords` - an array of keywords, which are put in the `meta` tag
  in the page head
* `baseurl` **required** - make this the repository name for your
  class on Github so the slides can be published via Github pages.

The `_config_publish.yml` file currently only contains the site's URL,
which to use Github pages for slide publishing doesn't need to be
changed.
