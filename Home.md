Welcome to the Cala_Mondrago wiki!

Logos and trademarks belong to their respective owners.

# Installation

Mind that if any sophisticated installation fails for whatever unexpected reason you can still [browse the online version](http://omerkel.github.io/Cala_Mondrago/html5/src/).

After visiting the [online version](http://omerkel.github.io/Cala_Mondrago/html5/src/) your appcache shall be populated if you allow the appcache usage. Then you can simply use a bookmark and start the Mondrago game even in offline mode then.

In case you like to point to a manifest file to install on FxOS as a hosted webapp please refer to
* http://omerkel.github.io/Cala_Mondrago/html5/src/manifest_hosted.webapp

To get an install package using the manifest.webapp for FxOS simply zip the content of the src folder as found at 
* https://github.com/OMerkel/Cala_Mondrago/tree/master/html5/src

# Online usage of Mondrago

_Start an online_ __Mondrago__ _session on_ http://omerkel.github.io/Cala_Mondrago/html5/src/

## Known issues

### Mozilla Firefox 27 on Android 4...
... [fennec-27.0.multi.android-arm.apk](http://ftp.mozilla.org/pub/mozilla.org/mobile/releases/27.0/android-armv6/multi/) is known to cause unexpected behavior.

* As soon as you select one of your pawns the available legal moves are displayed correctly. Now even if you select a place that is actually out of legal range it looks like a best guess is performed and the corresponding pawn moves. Since this is not happening on other hardware/software setups this might be an issue of jQuery Mobile (third party library in use) or the fennec browser itself. Since the impact for game play is low this will most likely not be fixed. If this is disturbing to you the recommendations are
    * either to use Google Chrome on Android for this purpose, or
    * use the Dalvik Byte Code *.apk version from http://sourceforge.net/projects/calamondrago/ 

### Mobile Safari on iPad...
... hangs on initializing the game. 

* iOS Safari < 5.0: This is due to __Javascript HTML5 Web Worker API__ being used. You can find the [Web Worker specification at W3C](http://www.w3.org/TR/workers/) (World Wide Web Consortium). Mobile Safari < 5.0 on an iPad/iPod does not support HTML5 Web Workers yet (source: http://caniuse.com/#feat=webworkers ). Funny thing to see Safari 5.1.7 on Desktop (non mobile) does definitively work well.
    * an alternative might be to use any available different browser following open web standards including HTML5 Web Workers already.

* iOS Safari >= 5.0 has not been tested so far. To test the configuration I have to get in hold of such a mobile device with Javascript Debugging enabled plus working console log. If adaptations are necessary then reproduction of behavior and analysis has to be done. Just in case of any issues: if I will find some spare time this could be addressed eventually then.

### Older IE...
... prior to IE 10 are not supported. __Javascript HTML5 Web Worker API__ is used. You can find the [Web Worker specification at W3C](http://www.w3.org/TR/workers/) (World Wide Web Consortium). These are supported in [IE 10 according to MSDN](http://msdn.microsoft.com/en-US/us-us/library/ie/hh673568%28v=vs.85%29.aspx) now.

* Thus if your MS operating system does not support IE >= 10 versions you might have to use a different browser (or update the system itself).
