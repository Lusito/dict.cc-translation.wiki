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
Back in the days, I injected HTML into the web-page to display these small translation boxes.
This caused some issues on the page itself and the stylesheet of the web-page interfered with the look of the translation boxes. Not very nice, but it worked most of the time.

## Porting this add-on from XUL to Add-On SDK
In 2016 add-on developers where asked to port their add-ons to the new SDK, in preparation for the Firefox multi-process support.
At first, I wasn't really excited, since it meant a shitload of work to get everything done. But in April 2016 I started working on it, and the result was quite satisfying. The new SDK had a lot of new features and made a lot of things easier.. still was a shitload of work to port it.

The biggest benefit from this port was the support for overlay-panels. An overlay panel is basically a window without titlebar and borders. With these I could stay away from modifying the HTML of the visited website. No styling issues anymore. It also allowed an alternative way to display temporary popups for pocket.dict.cc and syn.dict.cc, which would be removed when they lost focus. Sidebar support was added as well.


## Now Web-Extensions..
Web-Extensions is an attempt at creating support for extensions that work on all (participating) browsers.
Google and Opera started this while Mozilla already had a huge extension system in place.
Now Mozilla wants to jump on the wagon, which at first sounds like a neat idea.

Here's the problem: Web-Extensions are very limited in what they can do. 
- A lot of the old extensions can not be ported at all.
  - Extensions which made Firefox great like Firebug, DownloadThemAll, Classic Theme Restorer, etc. are impossible with web-extensions.
- Some of the old extensions can be ported to Web-Extensions.
  - That doesn't mean the extension authors will actually do it.
- The rest (like mine) are a lot of work to port and might be crippled along the way.

## The future of this add-on
So, I decided to port the add-on to web-extensions anyway, but mainly so I can move to chrome or chromium as soon as possible, since they are faster, more stable and they don't alienate their userbase every few month. Besides, Mozilla tries to make Firefox more like chrome every day, so why not use the real deal instead?

As long as it's not too much work, I will make it work with Firefox as well, since some of you might stay loyal to Firefox.

Here are the things I had to cripple along the way:
- Overlay panels are not available in web-extensions.. so I needed to move back to injecting HTML into the website itself.
  - I found a way to reduce the impact of the websites stylesheet on the Micro-Panel, but there might still be issues.
  - Overlay popups, showing pocket.dict.cc and syn.dict.cc temporarily will not work anymore.
- I can't freely customize the context-menu items. It is possible to create multiple entries, but as soon as there is more than one item, they will be moved in a submenu named after the add-on.
  - So gone is the option "Show first translation at top level"
- There is no sidebar support in web-extensions.
  - Mozilla is working on sidebar support, but in a very crippled way, which does not allow me to programmatically show it. You'd have to open it manually before I can show translations in it..

What's been added:
- Since (at least in chrome), an add-on button will be added to the toolbar/UI with no way to stop it (you can move it to the menu, but it will still be there), I wanted to make some use of it.
  - This button will now show a popup on click. Here you can manually enter text to be translated.