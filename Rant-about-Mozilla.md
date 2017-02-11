(Work in progress rant)

As some of you might know, Mozilla will discontinue all add-ons except web-extensions, saying web-extensions are the future.

# Long Story Short

- I had to seriously cripple the dict.cc add-on to make it work with web-extensions.
- Some features have been lost completely, (probably) never to return.
  - For example the Sidebar and the Overlay-Panels
- The Micro-Panel has to be hacked into the active web-page, which might cause problems with the web-page itself.

# The whole Story

## Some basics
Just to clarify, these kind of extensions currently exist in Mozilla Firefox:
- XUL Extensions
  - This was the first kind of extensions and was quite powerful. The whole browser was customizable and you could easily write custom user-interfaces.
  - But it was also messy, as things kept changing, making it difficult to maintain add-ons.
- Add-On SDK Extensions
  - This came at a later point and tried to get away from XUL. It was a standardized way of creating extensions so maintaining compatibility was not that big of an issue anymore.
  - Plus, it allowed multi-process support (Firefox Electrolysis) and restart-less add-ons
- Web-Extensions
  - This is an API created by Chrome and Opera. It only supports some very basic operations and almost no customization of the browser UI.

## The first version of this add-on in XUL

I started the add-on when XUL was the only way to do it.
Back in the days, I injected html into the web-page to display these small translation boxes.
This caused some issues on the page itself and the stylesheet of the web-page interfered with the look of the translation boxes. Not very nice, but it worked most of the time.

## Porting this add-on from XUL to Add-On SDK
In 2016 add-on developers where asked to port their add-ons to the new SDK, in preparation for the Firefox multi-process support.
At first, I wasn't really excited, since it meant a shitload of work to get everything done. But in April 2016 I started working on it, and the result was quite satisfying. The new SDK had a lot of new features and made a lot of things easier.. still was a shitload of work to port it.

The biggest benefit from this port was the support for overlay-panels. An overlay panel is basically a window without titlebar and borders. With these I could stay away from modifying the html of the visited website. No styling issues anymore. It also allowed an alternative way to display temporary popups for pocket.dict.cc and syn.dict.cc, which would be removed when they lost focus. Sidebar support was added as well.


## Now Web-Extensions..
Web-Extensions is an attempt at creating support for extensions that work on all (participating) browsers.
Google and Opera started this while Mozilla already had a huge extension system in place.
Now Mozilla wants to jump on the waggon, which at first sounds like a neat idea.

Here's the Problem: Web-Extensions are very limited in what they can do. 
- A lot of the old extensions can not be ported at all.
  - Extensions which made Firefox great like Firebug, DownloadThemAll, etc. are impossible with web-extensions.
- Some of the old extensions can be ported to Web-Extensions.
  - That doesn't mean the extension authors will actually do it.
- The rest (like mine) are a lot of work to port and might be crippled along the way.

.. to be continued