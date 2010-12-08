Here's a list of meta information the F1 extension currently supports.  These are tags that can be placed in your HTML to more clearly define your page when a person goes to share it with the site of their choice.

## Title Formatting

The title allows the content provider to choose a title for the share which could be different from the page title tag.  Users may be able to edit this title before sharing.

[meta name=title](http://developers.facebook.com/docs/share)

The name="title" was the original Facebook share recommendation until they moved to the [Open Graph](http://opengraphprotocol.org/) system.  We still support this format because many sites adopted it.

```html
<head>
  <meta name="title" content="F1 by Mozilla Labs"/>
</head>
```

[Facebook Open Graph](http://opengraphprotocol.org/)
```html
<html xmlns:og="http://ogp.me/ns#">
<head>
  <meta property="og:title" content="F1 by Mozilla Labs"/>
</head>
```

[Google Chrome](http://www.google.com/chrome/intl/en/webmasters-faq.html#customshortcuts)

```html
  <head>
    <meta name="application-name" content="Gmail"/>
  </head>
```

## Description Formatting

This allows for the content provider to specify the secondary text that will accompany a link.  Users may be able to edit this text or remove it completely.

[meta name=description](http://en.wikipedia.org/wiki/Meta_element#The_description_attribute)

```html
<head>
  <meta name="description"
        content="F1 is a browser extension that allows you to share links in a
                 fast and fun way. Share links from within the browser, from any
                 webpage, using the same services you already know and love."/>
</head>
```

[Facebook Open Graph](http://opengraphprotocol.org/)

```html
<html xmlns:og="http://ogp.me/ns#">
<head>
  <meta property="og:description"
        content="F1 is a browser extension that allows you to share links in a
                 fast and fun way. Share links from within the browser, from any
                 webpage, using the same services you already know and love."/>
</head>
```

[Google Chrome](http://www.google.com/chrome/intl/en/webmasters-faq.html#customshortcuts)

```html
  <head>
    <meta name="description" content="Google's approach to email"/>
  </head>
```

## Long URL Formatting

[link rel=canonical](http://www.google.com/support/webmasters/bin/answer.py?hl=en&answer=139394)

```html
<head>
  <link rel="canonical" href="http://f1.mozillamessaging.com/"/>
</head>
```

[Facebook Open Graph](http://opengraphprotocol.org/)

```html
<html xmlns:og="http://ogp.me/ns#">
<head>
  <meta property="og:url" content="http://f1.mozillamessaging.com/"/>
</head>
```

[Google Chrome](http://www.google.com/chrome/intl/en/webmasters-faq.html#customshortcuts)

```html
  <head>
    <meta name="application-url" content="http://www.gmail.com"/>
  </head>
```


## Short URL Formatting

[Microformats Shortlink](http://microformats.org/wiki/rel-shortlink)

There are a number of different attempts at a standard for this, the rel="shortlink" appears to be the winning standard.  Note that Flickr for some reason uses id="shortlink" instead.

```html
<head>
  <link rel="shortlink" href="http://bit.ly/mozillaF1"/>
</head>
```


## Thumbnail Image Formatting

Thumbnail images allow the content provider to choose the image that will be represented in the share.  A user may still have the choice of multiple images or F1 may always provide a screenshot of the current page or no thumbnail at all.

[Facebook Open Graph](http://opengraphprotocol.org/)

```html
<html xmlns:og="http://ogp.me/ns#">
<head>
  <meta property="og:image" content="http://f1.mozillamessaging.com/i/f1LogoVert.png"/>
</head>
```

[Digg Thumbnails](http://about.digg.com/thumbnails)

```html
<head>
  <link rel="image_src" href="http://f1.mozillamessaging.com/i/f1LogoVert.png"/>
</head>
```

[Google Chrome](http://www.google.com/chrome/intl/en/webmasters-faq.html#customshortcuts)

```html
  <head>
    <link rel="icon" href="http://f1.mozillamessaging.com/i/f1LogoVert.png" sizes="32x32"/>
    <link rel="icon" href="http://f1.mozillamessaging.com/i/f1LogoVert48x48.png" sizes="48x48"/>
  </head>
```


## Site Name Formatting

Currently the Facebook Open Graph is the only system which offers a site name attribute.  This allows the interface to use a site name instead of the domain name of the page being shared.  e.g. "Your link from IMDB has been shared with Facebook" instead of "Your link from www.imdb.com has been shared with Facebook".

[Facebook Open Graph](http://opengraphprotocol.org/)

```html
<html xmlns:og="http://ogp.me/ns#">
<head>
  <meta property="og:site_name" content="Mozilla F1"/>
</head>
```

## Full Example Versions


### Standard element types that work with F1

For fuzzy definitions of "standard".

```html
<head>
  <link rel="canonical" href="http://f1.mozillamessaging.com/"/>
  <link rel="shortlink" href="http://bit.ly/mozillaF1"/>

  <meta name="title" content="F1 by Mozilla Labs"/>
  <meta name="description"
        content="F1 is a browser extension that allows you to share links in a
                 fast and fun way. Share links from within the browser, from any
                 webpage, using the same services you already know and love."/>

  <link rel="image_src" href="http://f1.mozillamessaging.com/i/f1LogoVert.png"/>
</head>
```

### Facebook Open Graph

[Facebook Open Graph](http://opengraphprotocol.org/)
```html
<html xmlns:og="http://ogp.me/ns#">
<head>
  <meta property="og:title" content="F1 by Mozilla Labs"/>
  <meta property="og:url" content="http://f1.mozillamessaging.com/"/>
  <meta property="og:image" content="http://f1.mozillamessaging.com/i/f1LogoVert.png"/>
  <meta property="og:site_name" content="Mozilla F1"/>
  <meta property="og:description"
        content="F1 is a browser extension that allows you to share links in a
                 fast and fun way. Share links from within the browser, from any
                 webpage, using the same services you already know and love."/>
</head>
```

### Google Chrome

[Google Chrome](http://www.google.com/chrome/intl/en/webmasters-faq.html#customshortcuts)

```html
  <head>
    <meta name="application-name" content="F1 by Mozilla Labs"/>
    <meta name="description" 
               content="F1 is a browser extension that allows you to share links in a
                 fast and fun way. Share links from within the browser, from any
                 webpage, using the same services you already know and love."/>
    <meta name="application-url" content="http://f1.mozillamessaging.com/"/>
    <link rel="icon" href="http://f1.mozillamessaging.com/i/f1LogoVert.png" sizes="32x32"/>
  </head>
```