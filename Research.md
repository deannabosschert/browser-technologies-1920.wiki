# * ⛲ Progressive Enhancement *
In this chapter we're gonna state a few standard web features that play a big role in web accessibility and performance.

## <strong>Table of Contents</strong>
  <!-- toc -->
- [* ⛲ Progressive Enhancement *](#----progressive-enhancement--)
- [📸 Images](#images)
  * [Examples](#examples)
      - [Amount of space images are taking up over the years](#amount-of-space-images-are-taking-up-over-the-years)
  * [Best practices](#best-practices)
  * [Why do this?](#why-do-this-)
  * [Tools](#tools-)
- [🅱️ Custom fonts](#custom-fonts)
  * [Examples](#examples-1)
      - [Icon fonts](#icon-fonts)
  * [Best practices](#best-practices-1)
  * [Why do this?](#why-do-this--1)
  * [Tools](#tools--1)
      - [Firefox. mobile](#firefox-mobile)
- [👩‍🎨 Color && Colorblindness](#color----colorblindness)
  * [Examples: graphs, maps, titles and games](#examples--graphs--maps--titles-and-games)
  * [Desktop](#desktop)
  * [Mobile](#mobile)
  * [Best practices](#best-practices-2)
  * [Why do this?](#why-do-this--2)
  * [Tools](#tools--2)
- [🖱️ Mouse/trackpad](#mouse-trackpad)
  * [Best practices](#best-practices-3)
  * [Why do this?](#why-do-this--3)
  * [Tools](#tools--3)
- [📶 Broadband](#broadband)
  * [Examples: image loading](#examples--image-loading)
  * [Unsplash](#unsplash)
  * [Metronieuws](#metronieuws)
  * [Best practices](#--best-practices--)
  * [Why keep this in mind?](#--why-keep-this-in-mind---)
  * [How to test?](#--how-to-test---)
  * [Tools](#--tools--)
- [👩‍💻 Javascript](#javascript)
  * [Examples](#examples-2)
  * [Best practices](#best-practices-4)
  * [Why do this?](#why-do-this--4)
  * [Tools](#tools--4)
- [🍪 Cookies](#cookies)
  * [Best practices](#best-practices-5)
  * [Why do this?](#why-do-this--5)
  * [Tools](#tools--5)
- [🏬 LocalStorage](#localstorage)
  * [Best practices](#best-practices-6)
  * [Why do this?](#why-do-this--6)
  * [Tools](#tools--6)

<!-- tocstop -->

# 📸 Images
## Examples

#### Amount of space images are taking up over the years
![visual representation of the amount of space images take up over the years](https://github.com/deannabosschert/browser-technologies-1920/blob/master/public/img/documentation/research/images/images_sizes.png)


## Best practices
- Make use of the right formats! For each case, make a based choice; PNG, JPEG, SVG, WebP?
- SVG is my go-to, ususally. Otherwise: PNG.
- Keep in mind that it is OUR problem as developers if (wonky or absent) images are causing any troubles, NOT the user's!
- Just use less images in general lol, less requests anyways.
- Respect the Save-Data HTTP header.
- Always use the `alt`- attributes, may always style 'em with css.
- In terms of semantical HTML; make use of the `<img>`-tag
- In terms of semantical CSS; make use of `background-image`

## Why do this?
- Not every browser will show every image you're using!
- Some browsers block images
- Some plugins block images
- Some providers make use of 'smart' adaptions
- Support (SVG, WebP..)
- Images won't always load (due to the CDN being down or just generally unreachable)
- Not all users are able-visioned


## Tools:
- Check if your site is still usable if you turn images off; Content settings > Don't show images
- Afbeeldingen - Resources
- Four years of page bloat:
http://www.soasta.com/blog/page-bloat-2015-web-performance-monitoring/
- The new Save-Data client hint HTTP header:
https://developers.google.com/web/updates/2016/02/save-data
- Google Chrome op Android komt nu ook met een image blocker:
http://www.theverge.com/2015/12/1/9827386/google-chrome-android-data-saver-image-blocking
- High performance images, Beautiful shouldn’t mean slow:
http://www.slideshare.net/guypod/high-performance-images-beautiful-shouldnt-mean-slow-velocity-eu-2015
- Styling alt (broken images): http://bitsofco.de/styling-broken-images/
- Responsive Images, Use Cases and Documented Code Snippets to Get You Started:
https://dev.opera.com/articles/responsive-images/
- PNG vs. GIF vs. JPEG vs. SVG:
http://stackoverflow.com/questions/2336522/png-vs-gif-vs-jpeg-vs-svg-when-best-to-use

*****

# 🅱️ Custom fonts
> Icon fonts, for example, contain icons that probably will be used to describe the categories/index on a webpage. If the font isn't loaded though, it doesn't look good and the icons will probably be displayed as squares or random letters. A font may be taken offline aswell, you'll never know.

## Examples
#### Icon fonts
Custom font contained the icons needed to describe the categories. Font isn't loaded and it doesn't look good. A font may be taken offline aswell, you'll never know.

![icon font missing at booking.com](https://github.com/deannabosschert/browser-technologies-1920/blob/master/public/img/documentation/research/custom_fonts/icons_font_missing.png)

![icon font missing at gemeente haarlem](https://github.com/deannabosschert/browser-technologies-1920/blob/master/public/img/documentation/research/custom_fonts/icons_font_missing_haarlem.png)

## Best practices
- Use SVG or PNG for icons
- Don't use icon-fonts as hacks (some hacks like this might be convenient, but they're usually not the best)
- Make use of good font stacks
- Make fonts optional and test your fallbacks 
- Try to make use of web safe fonts, and/or use them as fallbacks.


## Why do this?
- Not every browser will show the font like you intended it to show
- Content blockers exist
- Proxy browsers/feature phones exist
- Operating systems may display their default fonts instead
- Screen readers won't read the icons accurately anyways
- Not every standard/extension may be supported (TFF, WOFF?)


## Tools:
Turn your custom fonts off;
#### Firefox. mobile
![screenshot of how to turn of custom fonts for firefox](https://github.com/deannabosschert/browser-technologies-1920/blob/master/public/img/documentation/research/custom_fonts/turn_fonts_off_firefox.png)

#iOS, mobile
![screenshot of how to turn of custom fonts for ios](https://github.com/deannabosschert/browser-technologies-1920/blob/master/public/img/documentation/research/custom_fonts/turn_fonts_off_iOS.png)

*****


# 👩‍🎨 Color && Colorblindness
## Examples: graphs, maps, titles and games
## Desktop

**Graphs**

![Legend is based on color, without the color the chart is basically useless](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583927164179_statcounter_graph_bw.png)



![Legend is based on color aswell](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583927164196_ticketkantoor_graph_bw.png)
![The chart isn’t clear at all without the ability to see colors](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583927164215_ticketkantoor_graph_color.png)


**Route planner**

![Planning your route via Google Maps still works okay; route is visible and stands out](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583927186704_googleMaps_route_bw.png)

![The rest of Google Maps also still looks okay and usable](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583927186681_googleMaps_Bw.png)

![The route of viamichelin is visible in color](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583927186734_viamichelin_route_color.png)
![The route of viamichelin isn’t visible when colorblind](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583927186745_viamichelin_route_bw.png)



**Seat picker**

![It’s impossible to see which kind of seat (+price) is located where](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583927212535_atg_seatPicker_bw.png)

![The difference between ‘available’ and ‘unavailable’ is distinguishable](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583927212484_ticketmaster_seatPicker_1_bw.png)
![However, the ‘also available’ isn’t very much distinguishable](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583927212498_ticketmaster_seatPicker_2_bw.png)


**Color picker**

![To be fair, the website of Adobe Kulur is specifically directed at people searching for color combinations but it still slacks in support via naming of the colors](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583927287248_adobeKulur_colorCombinations_bw.png)
![](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583927287258_adobeKulur_colorWheel_bw.png)


**Games**

![When playing bubble shooter, you have to shoot the ball towards balls with the same color to delete them. The goal is to erase as many balls as possible in a small period of time. As all shapes are the same, distinguishing the colors in the given timeframe. many be a big challenge for colorblind people.](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583927287277_bubbleShooter_bw.png)


**Regular contrast between text and background**

![The words ‘bootcamp circuit training’ aren’t very visible in a dark colored font.](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583927287302_rebornSports_bw.png)



## Mobile

**Chats**

![Group chat members are distinguishable by name and color](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583927381543_whatsApp_color.png)
![Group chat members are only distinguishable by name; the colors are too much alike](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583927381525_whatsApp_bw.png)


## Best practices
- Try to use as much as high contrast as possible so text or blocks won’t blend too much into the background
- When graphs are displaying, be aware that a legend is usually based on color. Try to make use of patterns or shapes besides color-only as they can be distinguished too, even if the user is color blind.
- When selecting tickets for a show/performance and having to choose a seat, have the price/kind of seats distinguished by something other than color-only.
- Check the color contrast of your website with a plugin, website or something along those lines
- Test your website on another screen

## Why do this?
- Not everyone sees the same colors in the exact same way
- Colorblindness
- Some e-readers only display in black and white
- Sunlight shining upon your screen
- Badly calibrated screens
- Apple's True Tone might be misbehaving


## Tools:
- https://www.checkmycolours.com/#
- https://chrome.google.com/webstore/detail/colorblindly/floniaahmccleoclneebhhmnjgdfijgg
- https://www.vice.com/nl/article/vbknv4/kleurenbind-chrome-extensie-plugin-kleurenblindheid
- https://github.com/btholt/postcss-colorblind


*****


# 🖱️ Mouse/trackpad

> Not everyone is able to use a mouse or the trackpad. One might not own a mouse, trackpad breaks, doesn't have enough stability in their hands for the sensitive movements of the mouse/trackpad. Some just like to use just the keyboard, too.

## Best practices
- As always, make sure you use neat, semantic HTML so the tab order will appear logical
- Pay attention to the correct usage of elements like `<a>`, `<button>`, `<input>`, `<select>` etc
- Don't try to 'fix' stuff with the usage of `tabindex`
- Apply `:focus` styles in css
- Don't go for ARIA-labels by default; go for correct coding by default

## Why do this?
- Not everyone owns a mouse (or trackpad)
- Not everyone is able or wants to use a mouse/trackpad
- Batteries may be empty
- If I angrily yeet my mouse across the room it would be nice to at least be able to use my pc until I can get a new one
- Broken arms don't go well with mouse sensitivity


## Tools:
- Keyboard
- Or: head tilt! I've tried this one out and it works surprisingly well.


*****

# 📶 Broadband
## Examples: image loading
## Unsplash

**Thumbnails**

![Surprisingly, Unsplash is [probably] first loading the originally uploaded profile picture in full size and then makes a thumbnail out of it on the spot. Then, the thumbnail is uploaded.](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583928303830_unsplash_profilePicture.png)

When you’re visiting a profile-page on Unsplash, one of the first things that’s loaded is the profile picture. What’s remarkable is that they first load the originally uploaded picture (full-size), then make a thumbnail out of it, then upload the thumbnail again. This seems to be a bit devious as it’s a bit unnecessary to load the same image twice (especially if the first image is full-size and six times as big as the thumbnail. Why not convert the profile pic to a thumbnail right away when it’s uploaded by the user of that page? Saves data, saves loading time.


## Metronieuws
**Placeholders**

![](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583928380579_metroNieuws_placeholder_1.png)


As shown, metro firstly loads the images that add value to the actual content on the site. What’s remarkable is that the two top images are added firstly and only then the placeholder for images is loaded. Why would they go for that?

Advertisements

![first screenshot of advertisement loading](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583928497648_metroNieuws_advertisement_1.png)

![second screenshot of advertisement loading](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583928497668_metroNieuws_advertisement_2.png)
![third screenshot of advertisement loading](https://paper-attachments.dropbox.com/s_5BF35D1240A6D563DE719889CCC922379A8F175CC8108DCC3210A213401458E4_1583928497691_metroNieuws_advertisement_3.png)


The advertisement is loaded last on the page, what’s remarkable here is that the advertisement itself is loaded first, then the ‘info’-icon and only then the triangle on top of that.

## **Best practices**
- Keep control over what’s loaded first and thus make sure that the critical content is displayed first
- Work with a Performance Budget
- Know the HTML parser (recognize blocking requests)
- Give the user feedback on the progress whilst loading
- Make use of a skeleton UI, for example


## **Why keep this in mind?**
- Not everyone has quick internet, at least not as quick as we (probably) have during development
- Sometimes your mobile says ‘not today’ and will only use 3G
- Mobile data running out
- Lots of people at big events, all on the same network
- WiFi on the train is still a lie
- Dataroaming abroad
- Some providers just suck

## **How to test?**
- Go to the devtools and examine the ‘network’ tab closely (throttling)
- Go to devtools and run Lighthouse under the ‘audit’ tab
- Take the train from Hoorn to Amsterdam and make sure to go via Zaandam


## **Tools**
- [https://developers.google.com/web/tools/chrome-devtools/profile/network-performance/network-conditions](https://developers.google.com/web/tools/chrome-devtools/profile/network-performance/network-conditions)
- [https://whatdoesmysitecost.com](https://whatdoesmysitecost.com/)
- [https://developers.google.com/speed/pagespeed/insights/](https://developers.google.com/speed/pagespeed/insights/)

*****

# 👩‍💻  Javascript

## Examples

The website of KLM is quite unusable without JavaScript

![screenshot of KLM site with JS]()
![screenshot of KLM site without JS]()


While the website of Booking.com is somehow still usable

![screenshot of booking.com site with JS]()
![screenshot of booking.com site without JS]()

## Best practices
- Follow basic PE reason; try to make as much functionality of your website work as possible in HTML/CSS only, then enhance with JS.
- Try to 'do your JS magic' serverside as much as possibly and serve html to the client
- Sometimes bugs are appearing across different browsers; fallbacks should work well enough.
- Fallbackfallbackfallback --> <noscript>?
- Try to avoid using JS for hamburger menus
- Just try to avoid using hamburger menus in general, anyways.


## Why do this?
- I completely turn off JavaScript when I have already read 3 free newspaper articles and want to read a 4th one and usually forget about that when I switch tabs. Sometimes I spend 5 minutes on that other tab clicking on a button that won't work without JS.
- Koop will definitely turn off JavaScript
- That are probably the only two cases but it's a good practice to take the possibility into account due to other minor/'edge' cases
- CDN's, proxies, errors, adblockers, noScript plugin, content blockers etc may mess with your JS
- Parser will stop at an error anyways so booooooooo


## Tools:
- quirksmode.org/js/contents
- molily.de/javascript-failure


*****

# 🍪 Cookies
Server-side.

****
## Best practices
- Make use of other identifiers (ip, etc)
- Put into queryparam and read server-side
- Don't make essential functions rely on cookies/LS


## Why do this?
- Some people specified that they don't want to be tracked (User Settings & preferences)


## Tools:
- DevTools or browserplugin/settings to turn of cookies.


*****


# 🏬 LocalStorage
Client-side.

## Best practices
- Also save important data in sessions/cookies
- Don't put complete datasets into LocalStorage
- Try to use sessions by default, or other cloud storage to avoid data loss


## Why do this?
- You can't store more than 5mb anyways, and only in strings.
- Keep in mind that LS isn't very safe; possible to inject data via console


## Tools:
- Browser tools/options (DevTools)

