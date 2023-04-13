# deployment: android server

In production, the tuyaDEAMON must run in a dedicated HW server 24/7. 

You can choose between many options. 

![](https://github.com/msillano/tuyaDAEMON/blob/main/pics/android2.0.jpg)

I like, for my dedicated servers that work 24/7, to use a Tv Box. Why? They are small, ready to use, with a good case, and require little power (5V, 2A) easily upgradable to UPS.  For tuyaDAEMON I used the rooted model **H96 MAX 3318** (_Android 10.0 Smart TV Box Rockchip RK3318 4GB RAM 32GB ROM BT4.0 USB3.0 2.4G 5G Dual WIFI 3D 4K HDR Media Player_).
For less than USD 35, you get the [model 4GB/32GB](https://it.aliexpress.com/item/33017414051.html), what more? Maybe you wanna use a [Raspberry](https://it.aliexpress.com/item/4000054868537.html)? You can, we live in a free world.

![H96-MAX](https://github.com/msillano/tuyaDAEMON/blob/main/pics/H96_MAX.jpg)

In setup, I use a  mouse and keyboard via USB dongle, then I control it from my main PC.

The required SW:
- [Termux](https://termux.com/), Linux 4.4 for node-red (a free version on [F-Droid](https://f-droid.org/en/packages/com.termux/)).
    _The instruction to install node-red on Android can be found in the [node-red site](https://nodered.org/docs/getting-started/android)._
- [Daily Update Server 2.4.2](https://android-apk.org/com.andi.serverweb/17942751-bit-web-server), a 'AAMP': LIGHTTPD as Web Server, PHP, MYSQL, PhpMyAdmin, MSMTP. 
- For remote file management we have two options:
   - [File Explorer WiFi](https://play.google.com/store/apps/details?id=com.dooblou.WiFiFileExplorer) using a browser as client.
   - [Tiny FTP server](https://m.apkpure.com/it/tiny-ftp-server-free/ar.com.lrusso.tinyftpserver.free) using as client or [Windows 'File Explorer'](https://www.howtogeek.com/272176/how-to-connect-to-ftp-servers-in-windows-without-extra-software/#:~:text=To%20connect%20to%20an%20FTP,“Add%20a%20network%20location”.&text=Go%20through%20the%20wizard%20that,Choose%20a%20custom%20network%20location”.) (slow), or [WinSPC](https://winscp.net/eng/download.php) (better).

Continue the installation as [usual.](https://github.com/msillano/tuyaDAEMON/blob/main/tuyaDAEMON/README.md#installation).

Of course, I use my main Windows PC as a development environment. Updating the remote is easy: I open 2 node-red windows on the screen (local and remote) and export the flows to the clipboard from the PC then import them on the server.

# 2022 update

I found myself in the position of needing another 24/7 TuyaDAEMON server for the beach house, for a typically domotic application: control of energy consumption and management of solar panels, management of air conditioners, and garden watering.
The goal is to get a professional look, as I will use the TV screen in the living room, with small applications on the phone for the most frequent commands. Graphs and statistics via a cloud or via WEB server with dynamic DSN [no_ip](https://www.noip.com).
The tuyaDAEMON autostart is mandatory for this server.

The starting HW is an X88 PRO [Android 11, 4GB RAM 32GB ROM](https://www.amazon.it/gp/product/B08CN5376F/ref=ppx_yo_dt_b_asin_title_o02_s00) with a mini keyboard included (€ 43.99).

<img src="https://github.com/msillano/tuyaDAEMON/blob/main/pics/android02.jpg?raw=true" width=400, heigth=500 />

First of all I installed (download the `APK` file, then open the `FileBrowse` APP, and go to `Download` dir and click and install the `APK` file):

**a)** **MacroDroid** from [APKpure](https://apkpure.com/macrodroid-device-automation/com.arlosoft.macrodroid/download), to make the start automatic and for the management of shortcuts.

**b)** **Termux 118** (Android 7+) from [f-droid](https://f-droid.org/en/packages/com.termux/). The next 119 version should be compatible from Android 5+. For more info see [Termux-installazione](https://github.com/termux/termux-app#Installation).

**c)** **ftpd** installed inside Termux. Using the [instructions](https://wiki.termux.com/wiki/Remote_Access) I installed the FTP as service. In short:

              pkg update
              pkg upgrade
              pkg install busybox termux-services   
                - restart (Android 'Settings', then 'Device preference', then 'About', then 'Reboot').
                - fire Termux
              sv-enable ftpd
              sv up ftpd

Note on the keyboard: _The small keyboard works well, except for some keys (CR, '/', '-' etc.) in some contexts. Instead of trying to fix it, I used a mix of HW keyboard and the on-screen virtual keyboard, smooth and quick enough to accomplish the required task._

SFPT: _You can install also a safer SFTP, I don't install it because I use FTP only in the development phase._

Test with an FTP client at port: 8021, name: `root`, password: none, dir: `/data/data/com.termux` (on Windows I use [WinSCP](https://winscp.net)). 

You can get access to internal storage (see [here](https://wiki.termux.com/wiki/Internal_and_external_storage)) and you can remotely edit any Termux file, setup a WEB application, create scripts, etc. as if everything were local.
Note for Windows users: _take care to use the 'Unix' line terminator (only 'LF') when you edit remote script files, else you get garbled messages 'File not found' etc... I use, on Windows, `WinSCP` + external editor `Notepad++`._

To enable Shared and External storage (sdcard, download, etc...), do:

              termux-setup-storage

Verify that you can access shared storage `ls ~/storage/shared`. If the test fails, see the workaround for Android 11  [here](https://wiki.termux.com/wiki/Internal_and_external_storage).


**d)** **utils** required by LAMP installation:

              pkg install git bc  ncurses-utils

**e)** **LAMP** The complete instructions are [here](https://github.com/mayTermux/lampTermux). In short:
             
              git clone https://github.com/mayTermux/lampTermux
              cd lampTermux
              ./install.sh

This will install:

             - Apache     v. 8.1          <top-box-IP>:8080
             - MariaDB    v. 2:10.9       <top-box-IP>:3306
             - PHP        v. 8.1
             - PHPMyAdmin v. 5.1.3        <top-box-IP>:8080\phpmyadmin

and the utility `lamp`.  Run `lamp` to enable the services.

Follow the [instructions](https://github.com/mayTermux/lampTermux#troubleshooting) to activate the first user with a password (e.g. 'root'/'root', as required by `PHPMyAdmin`) in `MariaDB` (after more users can be managed with PHPMyAdmin). In short:
  
                mysql -u $(whoami)  
                   // try also:  mysql -u root
                MariaDB [(none)]> use mysql;
                MariaDB [(mysql)]> set password for 'root'@'localhost' = password('root');
                MariaDB [(mysql)]> exit;

Verify that everything is working: I had to edit the `phpmyadmin/config.inc.ph` file, see the [Troubleshooting](https://github.com/mayTermux/lampTermux#troubleshooting).
 
**f)** **node-red**:  before installation, the following packages are suggested:

                pkg install clang make python pkg-config 

 _The instruction to install node-red on Android can be found in the [node-red site](https://nodered.org/docs/getting-started/android)._
In summary:

                 pkg install coreutils nano nodejs
                 npm i -g --unsafe-perm node-red
                 node-red -p:<port>  

**g)** I added also a little script (using nano) in `~/` (aka `/data/data/com.termux/files/home`): `gored.sh`, only one line

                 #!/data/data/com.termux/files/usr/bin/sh
                 node-red -p:2022

and I made the file executable: I use this to run _node-red_  from terminal

                 chmod 700 gored.sh
                 ./gored.sh

**h) Autostart**

 h.1) At _device boot_, to start `Termux`: I make a macro ('gotermux') in `MacroDroid`:
                
                 Trigger: 'Device Boot'
                 Actions:
                         - Wait for 1 second
                         - Launch Termux

 h.2) The services `ftpd, httpd, mysqld`, if enabled, will start automatically.

 h.3) To start `node-red`:

   - I created a file `~/.profile` that contains one line (see [here](https://wiki.termux.com/wiki/Termux-wake-lock)):
                       
                 termux-wake-lock

   - I created a file `~/.bashrc` (see [here](https://wiki.termux.com/wiki/Shells)):
                 
                #!/data/data/com.termux/files/usr/bin/sh
                node-red  -p 2022

**h.4)** More (optional):

 - **PAW Server** from _paw-android.fun2code.de_, a web server with extensions for Android ... (see also [termux-API](https://wiki.termux.com/wiki/Termux:API)): it might be useful.

 - A simple Android launcher (**Apex** from APKpure) to manage the overall look and feel in production.

 - A backup can be done via FTP, or see [here](https://wiki.termux.com/wiki/Backing_up_Termux):
this is my `backup.sh` file (very slow):
              
             #!/data/data/com.termux/files/usr/bin/sh
             tar -czfv ~/storage/dcim/termux-backup.tar.gz -C /data/data/com.termux/files ./home ./usr


and this is `restore.sh`:

             #!/data/data/com.termux/files/usr/bin/sh
             tar -xzf  ~/storage/dcim/termux-backup.tar.gz -C /data/data/com.termux/files --recursive-unlink --preserve-permissions

### TuyaDEAMON installation

Then I opened, on the development PC, two `node-red` windows: one local, the other connected to the Android server (in my case: `http://192.168.100.100:2022`):

1. Looking at the local list of installed nodes (`manage palette|Nodes`) I installed the same nodes in `node-red` on Android (`manage palette|Install`). Here my actual list for the full tuyaDAEMON:

             node-red-contrib-aedes
             node-red-contrib-config      
             node-red-contrib-jsontimer   
             node-red-contrib-looptimer-advanced
             node-red-contrib-play-audio
             node-red-contrib-rtl_433
             node-red-contrib-timerswitch
             node-red-contrib-tuya-smart-device
             node-red-contrib-ui-led
             node-red-dashboard
             node-red-node-base64
             node-red-node-mysql
             node-red-node-serialport (*)

_(*) note: Due to an issue in **node-serialport** this node doesn't work in Android, only in Windows and Linux. See also [node-serialport on Termux (Linux on Android)](https://github.com/serialport/node-serialport/issues/2620)._

2. Locally I opened the 'CORE' flow, then I did the `Export|current flow|Copy to clipboard` command.
3. In _node-red on Android_ I used `Import Nodes|Paste flow json`, executed `paste`, and chose `new flow`.

Last I used the `Deploy` command and **tuyaDAEMON** started working on the Android server. Driven by the error messages I had to:

1. Update `GLOBAL.remotemap` (Node '`* Global CORE config`') with the URLs of the new server.
2. Change `GLOBAL.instance_name` to the new name.
3. Update name/password for access to MariaDB (values are not copied from local by node-red for security) in '`MySQLdatabase configuration nodes`'. 
4. Used a `sql` file and PHPMyAdmin to create the required DataBase tables.

Now I can continue the custom configuration of the **tuyaDEAMON server** by eliminating the devices that are not needed in the new server, updating `alldevices`, and copying other modules (core_TRIGGER, core_MQTT...).

Enjoy.
