# What's new in 20.0?


## New Features

The first, and likely most noticeable, change in version 20.0.0 is the migration from a static to modular UI. This means that all the objects in the main OBS window can be moved around and even combined.

When you first launch OBS, it might not look that much different:

![OBS First Launch](https://pub.rachni.com/img/obs64_2017-08-07_14-29-55.png)

But if we take a peak at the View menu...

![View Menu](https://pub.rachni.com/img/2017-08-07_14-31-14.png)

We see some interesting new options! First step is to unlock the UI by un-checking "Lock UI" from the View menu. Now, you can see that there are a few more icons that weren't there before on the different sections of the main OBS window.

![Scenes Unlocked](https://pub.rachni.com/img/obs64_2017-08-07_14-33-32.png)

There is a now an undock and close icon in the title bar for all UI elements that can be adjusted. If you click and drag this title bar, you can slide the objects around to anywhere you want in the OBS window. You can even combine two objects into a single space, which then allows you to tab between them.

![Moving Scenes](https://pub.rachni.com/img/2017-08-07_14-58-58.gif)

If the undock button is clicked, that section of the UI will pop out into its own window, which can be moved and resized however you like. Try it out!

![All Objects Undocked](https://pub.rachni.com/img/chrome_2017-08-07_14-36-27.png)

To move any undocked window back inside the main OBS window, simply drag it back where you want it. They can be moved to any location, on any side of the preview, including above and below it.

![Redocking](https://pub.rachni.com/img/obs-modular-ui.gif)


- New theme
- Defaults button in filters/sources
- Locking of scene items (sources)
- Zoom the preview with scroll
- Audio clipping visual notification
- Stinger transitions
- FTL support

Source Updates
- VLC Network Caching
- Decklink auto feature
- Slideshow updates

General Updates
- --multi flag
- Fullscreen Projector now in view menu
- Twitch "Auto" selection
- AMF update

Bug Fixes
- Unsupported GPU crash
- Settings window size fix