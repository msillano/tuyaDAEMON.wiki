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

First of all I installed (first download the `APK` file, then open the `file` APP, goto `Download` dir and click and install the `APK` file):

**a)** **MacroDroid** from [APKpure](https://apkpure.com/macrodroid-device-automation/com.arlosoft.macrodroid/download), to make the start automatic and for the management of shortcuts.

**b)** **Termux 118** (Android 7+) from [f-droid](https://f-droid.org/en/packages/com.termux/). The next 119 version should be compatible from Android 5+. For more info see [Termux-installazione](https://github.com/termux/termux-app#Installation).

**c)** **ftpd** inside Termux, using the [instructions](https://wiki.termux.com/wiki/Remote_Access) I installed the FTP as service. In short:

              pkg update
              pkg upgrade
              pkg install busybox termux-services   
                - restart (long-click on console, then `more...` and 
              sv-enable ftpd
              sv up ftpd

Test with a FTP client at port: 8022, name: root, password: none, dir: `/data/data/com.termux`.

**d)** before LAMP, install the utils:

              pkg install git bc  ncurses-utils

**e)** The complete LAMP instructions are [here](https://github.com/mayTermux/lampTermux). In short:
             
              git clone https://github.com/mayTermux/lampTermux
              cd lampTermux
              ./install.sh
This will install:

             - Apache     v. 8.1
             - MariaDB    v. 2:10.9
             - PHP        v. 8.1
             - PHPMyAdmin v. 5.1.3

and the utility `lamp`.  Run `lamp` to start/stop the services.
Follow the [instructions](https://github.com/mayTermux/lampTermux#troubleshooting) to activate the first user in `MariaDB` (the following ones can be managed with PHPMyAdmin).
Verify that everything is working: I had to edit the `phpmyadmin/config.inc.ph` file, see the instructions.
 
**f)** install now node-red: see [here](https://nodered.org/docs/getting-started/android).
The following are suggested by 'node-red' installation:

                pkg install clang make python pkg-config 

 _The instruction to install node-red on Android can be found in the [node-red site](https://nodered.org/docs/getting-started/android)._
In summary:

                 pkg install coreutils nano nodejs
                 npm i -g --unsafe-perm node-red
                 node-red -p:<port>  

**g)** I added also a little script (using nano) in `~` (aka `/data/data/com.termux/files/home`), `gored.sh`:

                   node-red -p:2022

and I made the file executable: I use this to run _node-red_  (`> ./daemon.sh`).


**g)** 
some generic utilities: **Opera Mini**, **Aptoide**, **APKPure**, **F-Droid**.

More (optional):
- **PAW Server** from _paw-android.fun2code.de_, a web server with extensions for Android ... it might be useful.
- a simple launcher (**Apex** from APKpure) to manage the overall look and feel in production.


Then I opened, on the development PC, two node-red windows: one local, the other connected to the Android server (in my case: `http://192.168.100.100:2022`):
1. Looking at the local list of installed nodes (`manage palette|Nodes`) I installed the same nodes in node-red on Android (`manage palette|Install`).
2. Locally I opened the 'CORE' flow, then the I done the `Export|current flow|Copy to clipboard` command.
3. In _node-red on Android_ I used `Import Nodes|Paste flow json`, executed `paste`, chose `new flow`.

Last I used the `Deploy` command and **tuyaDAEMON** started working !. Driven by the error messages I had to:
1. Update `GLOBAL.remotemap` (Node '`* Global CORE config`') with the URLs of the new server.
2. Change `GLOBAL.instance_name` to the new name.
3. Update name/password for access to MariaDB (values are not copied from local by node-red for security) in '`MySQLdatabase configuration nodes`'. 
4. Used a `sql` file to create the required tables.

Now I can continue the custom configuration of the **tuyaDEAMON server** by eliminating the devices that are not needed in the new server, copying other modules, etc...
