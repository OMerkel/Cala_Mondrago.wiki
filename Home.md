<img src="http://omerkel.github.io/Cala_Mondrago/html5/res/logo-256-shadow_dark.png" alt="Mondrago Logo" width="128" /> __Welcome to the Cala_Mondrago wiki!__

Logos and trademarks belong to their respective owners.

# Installation

FirefoxOS users are able to simply and directly install from [Firefox Marketplace](https://marketplace.firefox.com/app/mondrago). <img src="http://omerkel.github.io/Cala_Mondrago/html5/res/marketplace_logo.png" width="128" />

On iOS like iPad/iPod with _latest updates installed_ simply use regular _Safari_ Browser and visit http://omerkel.github.io/Cala_Mondrago/html5/src/ Now select the option to save the application to the _home screen_ in _Safari_. An appropriate Mondrago logo will show up as an icon on home screen. The application is stored and installed on your device now and will run in fullscreen without any browser framing the Mondrago application. If just setting a _bookmark_ the browser will still build a frame around the running Mondrago application. Anyway it can run offline, too, from a bookmark.

If you installed it via a bookmark previously then you may have to delete the entry _omerkel.github.io_ in _Settings - Safari - Advanced - Website Data_ before.

| <img width="290" ondragstart="return false;" alt="Mondrago on iOS / iPad - Mondrago icon on home screen, own work, Oliver Merkel, Creative Commons License, This work is licensed under a Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License." src="http://omerkel.github.io/Cala_Mondrago/html5/res/Mondrago on iOS-icon on home screen.jpg" /> | <img width="290" ondragstart="return false;" alt="Mondrago on iOS / iPad - running as a normal fullscreen application, Oliver Merkel, Creative Commons License, This work is licensed under a Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License." src="http://omerkel.github.io/Cala_Mondrago/html5/res/mondrago_on_ios-normal_fullscreen_application.jpg" /> |
| --- | --- |
| Mondrago on iOS / iPad - Mondrago icon on home screen, own work, Oliver Merkel,<br /><a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/deed.en_US">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License</a>. | Mondrago on iOS / iPad - running as a normal fullscreen application, Oliver Merkel,<br /><a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/deed.en_US">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License</a>. |

Mind that if any sophisticated installation on any device fails for whatever unexpected reason you can still [browse the online version](http://omerkel.github.io/Cala_Mondrago/html5/src/).

After visiting the [online version](http://omerkel.github.io/Cala_Mondrago/html5/src/) your appcache shall be populated if you allow the appcache usage. Then you can simply use a bookmark and start the Mondrago game even in offline mode then.

In case you like to point to a manifest file to install on FxOS as a hosted webapp please refer to
* http://omerkel.github.io/Cala_Mondrago/html5/src/manifest_hosted.webapp

To get an install package using the manifest.webapp for FxOS simply zip the content of the src folder as found at 
* https://github.com/OMerkel/Cala_Mondrago/tree/master/html5/src

| <img width="200" ondragstart="return false;" alt="Mondrago on an FxOS Geeksphone Peak, own work, Oliver Merkel, Creative Commons License, This work is licensed under a Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License." src="http://omerkel.github.io/Cala_Mondrago/html5/res/mondrago_on_fxos.jpg" /> | <img width="380" ondragstart="return false;" alt="left: Mondrago HTML5 version, 2014, on Geeksphone Revolution, FirefoxOS. right: Mondrago Deluxe Edition, 1992, U-Boot-Verlag, Berlin. Mind if running out of batteries the 22 years older version will still work, Oliver Merkel, Creative Commons License, This work is licensed under a Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License." src="http://omerkel.github.io/Cala_Mondrago/html5/res/mondrago_1992_edition_and_gp_rev.jpg" /> |
| --- | --- |
| Mondrago on an FxOS Geeksphone Peak, own work, Oliver Merkel,<br /><a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/deed.en_US">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License</a>. | left: Mondrago HTML5 version, 2014, on Geeksphone Revolution, FirefoxOS. right: Mondrago Deluxe Edition, 1992, U-Boot-Verlag, Berlin. Mind if running out of batteries the 22 years older version will still work, Oliver Merkel,<br /><a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/deed.en_US">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License</a>. |

# Online usage of Mondrago

_Start an online_ __Mondrago__ _session on_ http://omerkel.github.io/Cala_Mondrago/html5/src/

## Known issues

### Mozilla Firefox 27 on Android 4...
... [fennec-27.0.multi.android-arm.apk](http://ftp.mozilla.org/pub/mozilla.org/mobile/releases/27.0/android-armv6/multi/) is known to cause unexpected behavior.

* As soon as you select one of your pawns the available legal moves are displayed correctly. Now even if you select a place that is actually out of legal range it looks like a best guess is performed and the corresponding pawn moves. Since this is not happening on other hardware/software setups this might be an issue of jQuery Mobile (third party library in use) or the fennec browser itself. Since the impact for game play is low this will most likely not be fixed. If this is disturbing to you the recommendations are
    * either to use Google Chrome on Android for this purpose, or
    * use the Dalvik Byte Code *.apk version from http://sourceforge.net/projects/calamondrago/ 

### Older IE...
... prior to IE 10 are not supported. __Javascript HTML5 Web Worker API__ is used. You can find the [Web Worker specification at W3C](http://www.w3.org/TR/workers/) (World Wide Web Consortium). These are supported in [IE 10 according to MSDN](http://msdn.microsoft.com/en-US/us-us/library/ie/hh673568%28v=vs.85%29.aspx) now.

* Thus if your MS operating system does not support IE >= 10 versions you might have to use a different browser (or update the system itself).

### Mobile Safari on iPad/iPod...
... hangs on initializing the game on older Safari/iOS versions. 

* try updating to latest version of your iOS. Mondrago is __definitively working__ as expected __on iPod Touch 4th Generation Version 6.1.5 (10B400)__. This has been successfully tested.

* iOS Safari < 5.0: This is due to __Javascript HTML5 Web Worker API__ being used. You can find the [Web Worker specification at W3C](http://www.w3.org/TR/workers/) (World Wide Web Consortium). Mobile Safari < 5.0 on an iPad/iPod does not support HTML5 Web Workers yet (source: http://caniuse.com/#feat=webworkers ). Funny thing to see Safari 5.1.7 on Desktop (non mobile) does definitively work well.
    * an alternative might be to use any available different browser following open web standards including HTML5 Web Workers already.

| <img width="610" ondragstart="return false;" alt="Mondrago on an iOS/Safari (iPod), own work, Oliver Merkel, Creative Commons License, This work is licensed under a Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License." src="http://omerkel.github.io/Cala_Mondrago/html5/res/mondrago_on_ios.jpg" /> |
| --- |
| Mondrago on an iOS/Safari (iPod), own work, Oliver Merkel,<br /><a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/deed.en_US"><img alt="Creative Commons License" style="border-width:0" src="http://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/deed.en_US">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License</a>. |
