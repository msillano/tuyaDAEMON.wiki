# deployment: server

The tuyaDEAMON must run in a dedicated HW server 24/7. 

You can choose between many options. I like, for my dedicated servers that work 24/7, to use a Tv Box. Why? They are small, ready to use, with a good case, and require little power (5V, 2A) easily upgradable to UPS. I used the model **H96 MAX 3318** (Android 10.0 Smart TV Box Rockchip RK3318 4GB RAM 32GB ROM BT4.0 USB3.0 2.4G 5G Dual WIFI 3D 4K HDR Media Player).
For less than USD 35, you get the [model 4GB/32GB](https://it.aliexpress.com/item/33017414051.html), what more? Maybe you wanna use a [Raspberry](https://it.aliexpress.com/item/4000054868537.html)? You can, we live in a free world.

![H96-MAX](https://github.com/msillano/tuyaDAEMON/blob/main/pics/H96_MAX.jpg)

In setup, I use a  mouse and keyboard via USB dongle, then I control it from my main PC.

The required SW:
- [AWebServer](https://m.apkpure.com/it/awebserver-http-web-server-apache-php-sql/com.sylkat.apache): server Apache, MySQL, PHP, phpMyAdmin.
  _It comes with an FTP server, giving access only to the web dir: using as window client [WinSCP](https://winscp.net/eng/download.php) you can click on a remote file and edit it, as with local files. Perfect for PHP._
- [Termux](https://termux.com/), linux 4.4 for node-red (a free version on [F-Droid](https://f-droid.org/en/packages/com.termux/)).
    _The instruction to install node-red on Android can be found in the [node-red site](https://nodered.org/docs/getting-started/android)._
- I like also the [File Explorer WiFi](https://play.google.com/store/apps/details?id=com.dooblou.WiFiFileExplorer) to get good access to the server.

Of course, I use my main PC as a development environment. Updating the remote is easy: I open 2 node-red windows on the screen and export the flows to the clipboard from the PC then import them from the clipboard on the server.

### autostart
It is very usefull to have this function in a stand alone server.

  **Termux**

- Download [Termux-boot](https://f-droid.org/en/packages/com.termux.boot/) from same repository as Termux, to avoid version problems. You must create the file `~/.termux/boot/start_red` ([see here](https://github.com/termux/termux-boot/issues/47)):

````
    #!/data/data/com.termux/files/usr/bin/sh
    termux-wake-lock
    node /data/data/com.termux/files/usr/bin/node-red  -u /sdcard/hal2021
````
   - Using the `-u` parameter you can set the `node-red` working dir in a place accessible by you from remote.
   - Using the `-u  <dir01>` and `-p  <port01>` parameters you can have multiple instances of node-red running in same server.
   - Use also chmod to make it executable (`chmod 777 start_red`).

  **servers**


 