<img src="http://omerkel.github.io/Cala_Mondrago/html5/res/logo-256-shadow_dark.png" alt="Mondrago Logo" width="128" /> __Welcome to the Cala_Mondrago wiki!__

Logos and trademarks belong to their respective owners.

## Known issues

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
