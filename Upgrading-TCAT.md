Every now and then TCAT receives important upgrades or bugfixes. It is recommended to keep your installation up-to-date. Please follow these steps when upgrading your own installation.

* **Remove controller.php from your system crontab.**

Use the command crontab -e to edit the crontab. Make sure you edit the crontab as the user for which you made dmi-tcat/logs, dmi-tcat/proc and dmi-tcat/analysis/cache writeable.

Prepend your crontab line with the comment symbol # during the upgrade.

`# * * * * * (cd /var/www/dmi-tcat/capture/stream/; php controller.php)`

* **Kill all running dmitcat processes (or reboot your server).**

You need to make sure TCAT is not running. Either reboot your server, or kill the processes manually.
For manual killing, log in to your server or console, then find all the processes related to TCAT and kill them one-by-one. Example:

```bash
$ ps aux | grep php | egrep 'tcat|controller'
john      426  0.0  0.3 262188 14848 pts/5    S    16:09   0:00 /usr/bin/php /var/www/dmi-tcat/capture/stream/dmitcat_follow.php
john    32638  0.5  0.3 263568 15876 pts/5    S    16:08   0:07 /usr/bin/php /var/www/dmi-tcat/capture/stream/dmitcat_track.php
john    32655  0.7  0.2 263568 15876 pts/5    S    16:08   0:01 /usr/bin/php /var/www/dmi-tcat/capture/stream/controller.php
$ kill 426
$ kill 32638
$ kill 32655
```

_( the number in the column after john specifies the process ID you will need to kill )_

* **Completely remove all files in the proc/ directory.**

Log into your console or server, then head to the installation directory of tcat and execute:

```bash
$ rm -f proc/*
```

* **Do a git pull to get the latest version of the source code.**

Log into your console or server, then head to the installation directory of tcat and execute:

```bash
$ git pull
```

* **_(OPTIONAL)_ Upgrade your database using the upgrade script.**

New releases of TCAT may involve significant changes in the database architecture. Such changes are _not_ executed automatically, because they might take a very long time to complete. Please read the release announcements for specifics.

The general procedure to keep your database architecture up-to-date is very simple. Log into your console or server, then head to the installation directory of TCAT and execute:

```bash
$ cd common/
$ php upgrade.php
```

* **Re-enable controller.php in your system crontab.**

We are ready to bring TCAT back online. Remove the comment symbol # you've added in an earlier step and the track processes should start automatically

* **Inspect the contents of controller.log**

The root folder of your TCAT installation contains a folder called logs with all the logfiles. After a succesful upgrade, controller.log should look something like this:

```
2014-09-24 15:08:00 script track was not running - starting
2014-09-24 15:09:01 script track is running with pid [32638] and has been idle for 2 seconds
2014-09-24 15:10:04 script track is running with pid [32638] and has been idle for 12 seconds
2014-09-24 15:11:02 script track is running with pid [32638] and has been idle for 8 seconds
2014-09-24 15:12:09 script track is running with pid [32638] and has been idle for 18 seconds
```

If you get warning messages and TCAT is not capturing new tweets, please copy the error messages from controller.log and all recent messages from track.error.log, follow.error.log and onepercent.error.log when you file an issue here on Github.