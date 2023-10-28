To run Chiriboga directly on your computer, you need* a wamp (a webserver running on your computer).
1. If you are running Windows you can download UwAmp [from here](https://www.uwamp.com/en/), or on Mac you can use apache2 ([installed via brew](https://tecadmin.net/install-apache-macos-homebrew/)).
2. Download [the entire Chiriboga source](https://github.com/bobtheuberfish/chiriboga/archive/refs/heads/su2021-dev.zip) and extract it into the wamp's www folder.
3. Download [the images](https://chiriboga.sifnt.net.au/images_sg_su21_ms.7z), extract so there is now also an images folder alongside folders like cardrenderer and deck (please note most of the images are the property of [Null Signal Games](https://nullsignal.games/)).
4. Then you should be able to run Chiriboga by navigating to [localhost](http://localhost) in your browser while the wamp is running.

*For two reasons: 1) the game uses a php file to ensure the browser isn't using out-of-date game code, and php can't run without a webserver, and 2) browser security tends to prevent a lot of javascript code from running properly if you just open it as a file in the browser.