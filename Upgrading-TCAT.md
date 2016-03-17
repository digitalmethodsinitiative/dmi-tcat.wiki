Every now and then TCAT receives important upgrades or bug fixes. We distinguish regular feature upgrades from critical upgrades and important bug fixes. The administration panel will inform you whenever updates are available. It is recommended to keep your installation up-to-date. Please follow these steps when upgrading your own installation.

# Automatic upgrades

TCAT features the possibility to automatically update itself in the background. Both your codebase and your database will be upgraded. To enable automatic upgrades, you will need to edit your config.php file and modify two variables.

Change the AUTOUPDATE_ENABLED variable from false to _true_.

Set the AUTOUPDATE_LEVEL to the appropriate value. Legal values are: trivial, substantial and expensive

Since a lot of these update maintain locks on the database, capture may be blocked until the upgrade has finished. By setting the AUTOUPDATE_LEVEL to a lower value (such as trivial, or substantial for medium-sized datasets) you can avoid long lock times and interrupted captures. The downside will be that some upgrades, and therefore new features, may not become automatically available.

# Update through the administration panel

TCAT will display a message on the administration panel whenever a new update is available. By clicking on the upgrade link, a one-time background upgrade will be scheduled.

The AUTOUPDATE_LEVEL, as defined in config.php will be honored (see the description in the previous paragraph).

# Manually updating

## Short version
* log in to your server
* disable controller.php in your crontab
* kill all dmi-tcat processes (i.e. controller.php, dmitcat_*)
* remove all files in the proc directory
* pull the latest code
* run common/upgrade.php (see the [upgrade section](https://github.com/digitalmethodsinitiative/dmi-tcat/wiki/Upgrading-TCAT#upgrading-database-tables) below)
* re-enable controller.php in your crontab

## Long version

### Disable controller.php in your system's crontab

On your command line, type `crontab -e` to edit the crontab. Make sure you edit the crontab as the user for which you made dmi-tcat/logs, dmi-tcat/proc and dmi-tcat/analysis/cache writeable.

Prepend your crontab line with the comment symbol (#) during the upgrade. E.g.: `# * * * * * (cd /var/www/dmi-tcat/capture/stream/; php controller.php)`

Make sure to save your changes.

### Kill all running dmi-tcat processes

You need to make sure TCAT is not running. Either reboot your server, or kill the processes manually.
For manual killing, log in to your server or console, then find all the processes related to TCAT and kill them one-by-one. For example:
Log into your console or server, then head to the installation directory of tcat and execute:

```bash
$ ps aux | grep php | egrep 'dmitcat|controller'
john      426  0.0  0.3 262188 14848 pts/5    S    16:09   0:00 /usr/bin/php /var/www/dmi-tcat/capture/stream/dmitcat_follow.php
john    32638  0.5  0.3 263568 15876 pts/5    S    16:08   0:07 /usr/bin/php /var/www/dmi-tcat/capture/stream/dmitcat_track.php
john    32655  0.7  0.2 263568 15876 pts/5    S    16:08   0:01 /usr/bin/php /var/www/dmi-tcat/capture/stream/controller.php
$ kill 426
$ kill 32638
$ kill 32655
```
_( the number in the column after john specifies the process ID you will need to kill )_

### Remove all files in the proc/ directory

Log into your console or server, then head to the installation directory of tcat and execute:

```bash
$ rm -f proc/*
```

### Pull the latest code

Now it's time to retrieve the latest version of DMI-TCAT. Log into your console or server, then head to the installation directory of dmi-tcat and execute:

```bash
$ git pull
```

### Upgrade your database using the upgrade script _(optional)_

See the [upgrade section](https://github.com/digitalmethodsinitiative/dmi-tcat/wiki/Upgrading-TCAT#upgrading-database-tables) below.

### Re-enable controller.php in your system crontab

We are ready to bring TCAT back online. Remove the comment symbol (#) you've added in an earlier step so that controller.php will start again automatically.

### Inspect the contents of controller.log

The root folder of your TCAT installation contains a folder called logs with all the logfiles. After a successful upgrade, controller.log should look something like this:

```
2014-09-24 15:08:00 script track was not running - starting
2014-09-24 15:09:01 script track is running with pid [32638] and has been idle for 2 seconds
2014-09-24 15:10:04 script track is running with pid [32638] and has been idle for 12 seconds
2014-09-24 15:11:02 script track is running with pid [32638] and has been idle for 8 seconds
2014-09-24 15:12:09 script track is running with pid [32638] and has been idle for 18 seconds
```

If you get warning messages and TCAT is not capturing new tweets, you can file an issue here on Github. Please copy the error messages from controller.log and all recent messages from track.error.log, follow.error.log and/or onepercent.error.log.

## Upgrading database tables

New releases of TCAT may involve significant changes in the database architecture. Generally, these apply only to new tables. We do _not_ apply such changes automatically, because if you have huge data sets they might take a very long time to complete. Please read the release announcements for specifics.

Before you run the upgrade script, stop all tracking and controller processes and disable the controller.php in your crontab (as specified above). 

The general procedure to keep your database architecture up-to-date is very simple. Log into your console or server, then head to the installation directory of TCAT and execute:

```bash
$ cd common/
$ screen
$ php upgrade.php
```

The screen command ensures the upgrade process will not be interrupted when your ssh session is terminated (use screen -r to restore your screen in that event).

The upgrade.php script is interactive. Trivial upgrades are executed automatically, but for any steps that _may_ take a long time to complete, a warning message is issued and you are asked a yes/no/all question whether to execute it. You will be presented a short message with the explanation of the upgrade and its complexity: substantial, or expensive.

A crude estimate is that non-expensive updates on a reasonably fast machine _and_ on a bin with less than 100.000 tweets should finish within several minutes. Expensive updates for bins under 30.000 tweets should take a similar amount of time.

If you are executing expensive updates on a very big database (with millions of tweets), be prepared for it to take multiple hours (or even days!) at least. During this update your capture will remain interrupted.

The upgrade.php script can be safely run multiple times. It will only consider bins and tables which need updates (and will thus not redo any completed operations).

**Command-line options for upgrade.php**

If you are confident you know what your are doing, you can instruct upgrade.php to execute certain steps, or all steps automatically. This allows you to run upgrade.php from cron and keep your database up-to-date without user interaction. Remember: executing the script while a track process on a bin is running is strongly discouraged, as a deadlock situation is likely to occur.

That said, these are the additional command-line options to upgrade.php

```
--non-interactive        ( run tcat without asking the user any questions )
--au0                    ( auto-upgrade everything upto level trivial; this is the default )
--au1                    ( auto-upgrade everything upto level substantial )
--au2                    ( auto-upgrade everything upto level expensive )
binname                  ( restrict updates to this bin, ignoring others; specify a single bin only )
```

**Handling upgrades to very big datasets**

When you must upgrade a large bin with minimal downtime, you could follow this procedure:

* stop TCAT
* run common/upgrade.php once and execute all non-expensive upgrades
* start TCAT again
* temporarily disable your big bin via the administration panel
* run: php common/upgrade.php bigbinname (this time _without_ stopping TCAT!)
* after the script has finished, re-enable the big bin via the administration panel

Repeating the last three steps bin by bin allows you to upgrade a server with large datasets.

