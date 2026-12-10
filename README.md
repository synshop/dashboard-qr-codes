# dashboard-qr-codes

Static HTML to show QR codes, shop hours and iFrame weather on SYN Shop
front kiosk monitor.

The `index.html` has 6 iframes that  load:
* This repo's `hours-qr-codes.html` on the top and middle-left
* An instance of [YANPIWS](https://github.com/mrjones-plip/YANPIWS) showing forecast and shop temps in the middle-left
* An instance of [Fobber](https://github.com/mrjones-plip/fobber) showing events and recent fobs in the lower right
* A dashboard from local Home Assistant showing items that are on and might be hot in the lower-left
* A dashboard from local flightaware pi showing planes in the sky above the shop in the top, bellow the welcome

![](screenshot.png)
