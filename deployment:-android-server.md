# deployment: android server

In production, the tuyaDEAMON must run in a dedicated HW server 24/7. 

You can choose between many options. 

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/android2.0.jpg)

I like, for my dedicated servers that work 24/7, to use a Tv Box. Why? They are small, ready to use, with a good case, and require little power (5V, 2A) easily upgradable to UPS.  For tuyaDAEMON I used the rooted model **H96 MAX 3318** (_Android 10.0 Smart TV Box Rockchip RK3318 4GB RAM 32GB ROM BT4.0 USB3.0 2.4G 5G Dual WIFI 3D 4K HDR Media Player_).
For less than USD 35, you get the [model 4GB/32GB](https://it.aliexpress.com/item/33017414051.html), what more? Maybe you wanna use a [Raspberry](https://it.aliexpress.com/item/4000054868537.html)? You can, we live in a free world.

![H96-MAX](https://github.com/msillano/tuyaDAEMON/blob/main/pics/H96_MAX.jpg)

In setup, I use a  mouse and keyboard via USB dongle, then I control it from my main PC.

The required SW:
- [Termux](https://termux.com/), linux 4.4 for node-red (a free version on [F-Droid](https://f-droid.org/en/packages/com.termux/)).
    _The instruction to install node-red on Android can be found in the [node-red site](https://nodered.org/docs/getting-started/android)._
- [Daily Update Server 2.4.2](https://android-apk.org/com.andi.serverweb/17942751-bit-web-server), a 'AAMP': LIGHTTPD as Web Server, PHP, MYSQL, PhpMyAdmin, MSMTP. 
- For remote file management we have two options:
   - [File Explorer WiFi](https://play.google.com/store/apps/details?id=com.dooblou.WiFiFileExplorer) using a browser as client.
   - [Tiny FTP server](https://m.apkpure.com/it/tiny-ftp-server-free/ar.com.lrusso.tinyftpserver.free) using as client or [Windows 'File Explorer'](https://www.howtogeek.com/272176/how-to-connect-to-ftp-servers-in-windows-without-extra-software/#:~:text=To%20connect%20to%20an%20FTP,“Add%20a%20network%20location”.&text=Go%20through%20the%20wizard%20that,Choose%20a%20custom%20network%20location”.) (slow), or [WinSPC](https://winscp.net/eng/download.php) (better).

Continue the installation as [usual.](https://github.com/msillano/tuyaDAEMON/blob/main/tuyaDAEMON/README.md#installation).

Of course, I use my main Windows PC as a development environment. Updating the remote is easy: I open 2 node-red windows on the screen (local and remote) and  export the flows to the clipboard from the PC then import them on the server.

Enjoy.

# 2022 update

I found myself in the position of needing another 24/7 TuyaDAEMOIN server for the beach house, for a typically domotic application: control of energy consumption and management of solar panels, management of air conditioners and garden watering.
The goal is to get a professional look, as I will use the TV screen in the living room, with small applications on the phone for the most frequent commands. Graphs and statistics via cloud or via WEB server with dynamic DSN (no_ip).

The starting HW is an X88 PRO [Android 11, 4GB RAM 32GB ROM](https://www.amazon.it/gp/product/B08CN5376F/ref=ppx_yo_dt_b_asin_title_o02_s00) with a mini keyboard included (€ 43.99) .

<img src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/android02.jpg?raw=true" width=400, heigth=500 />

First of all I installed some generic utilities: **Opera Mini**, **APKPure**, **F-Droid**.
Then I installed, after some research and trying:
- **Termux 118** (Android 7+) from F-Droid. The next 119 version should be compatible from Android 5+.
- **FTP Server Ultimate** (starts automatically)
- **KickWeb Server**. (you need to act on a button :() with web server, PHP, MySQL, phaMyAdmin.
These programs should start automatically on boot. I also installed:
- **MacroDroid** to try to make the start automatic (I have not succeeded completely yet), and for the management of shortcuts. As an alternative there is also Automate.
More:
- **PAW Server**, a web server with extensions for Android ... it might be useful.
- a simple launcher (Apex) to manage the overall look and feel in production.

