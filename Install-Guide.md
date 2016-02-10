### Automated install (for Debian and Ubuntu - also on Amazon EC2)

If your server is running Debian GNU/Linux 8.0 (Jessie) or newer, or Ubuntu 14.04 (Trusty) or newer, we recommend using our easy auto-installation script. The script will install all dependencies and make all appropriate configuration changes for you. For other systems, please read our [manual installation instructions](https://github.com/digitalmethodsinitiative/dmi-tcat/wiki/Install-Guide#manual-installation) below.

To start easy installation, please login to your Linux machine and become root (the administrative user). If your root account has its own password, type in the following in the terminal:

    su

Otherwise you will be using sudo, type in:

    sudo su

Execute the following command to install the prerequisite application curl:

    apt-get update ; apt-get install -y curl

Then, for Debian, run the command below:

    curl -s "https://raw.githubusercontent.com/digitalmethodsinitiative/dmi-tcat/master/helpers/tcat-deploy-debian.sh" -o /root/tcat-deploy-debian.sh ; /bin/bash /root/tcat-deploy-debian.sh

Otherwise, for Ubuntu, run the command below:

    curl -s "https://raw.githubusercontent.com/digitalmethodsinitiative/dmi-tcat/master/helpers/tcat-deploy-ubuntu.sh" -o /root/tcat-deploy-ubuntu.sh ; /bin/bash /root/tcat-deploy-ubuntu.sh

*Note for Ubuntu users*: the search on geographic boundaries is only available from Ubuntu 15.04 onwards as lower versions do not have MySQL 5.6 and the necessary PHP libraries.

You will be asked to enter a few things before you start the installation script:
* The hostname of your machine
* The Linux user name, password, and group name under which you want to run DMI-TCAT
* Your MySQL root user name and password
* A MySQL username and password for the DMI-TCAT database. If the user does not already exist, the installation script will make one for you.
* If you don't have one already, create a Twitter application on https://dev.twitter.com/apps/new
  * From the API Keys page you will need the "API key" and "API secret" 
  * Create an access token and use the "access token" and "access token secret"
* The desired username and password to access DMI-TCAT's analysis interface.
* The desired username and password to access DMI-TCAT's capture interface.

Once the script finished, DMI-TCAT will be operational and you can start by [creating your first query bin](https://github.com/digitalmethodsinitiative/dmi-tcat/wiki/FAQ#what-is-a-query-bin-and-how-can-i-formulate-queries).

### Manual installation

While DMI-TCAT's web interface is easy to use for non-technical people, installing DMI-TCAT currently requires you to have some knowledge of system administration via the command line. You should also be able to install and modify Apache and PHP and know how to administer MySQL. DMI-TCAT has been tested on both Linux and OSX.

Clone the GIT repository into your web directory: `git clone https://github.com/digitalmethodsinitiative/dmi-tcat.git` or download the zip from https://github.com/digitalmethodsinitiative/dmi-tcat/archive/master.zip

### Prerequisites

While capturing Twitter data from the streaming API does not need a lot of resources, the analysis of larger datasets (> 1 million tweets) can get slow. We strongly recommend using an SSD for database storage. Adding RAM and optimising the mysql configuration can also boost speed significantly. We recommend using the script available on http://mysqltuner.com to tweak your mysql config, and to set both the sort_buffer_size and myisam_sort_buffer_size as big as possible.

**Software**
* PHP >= 5.3 with the following:
 * cli so that it can be called from the command line too
 * mysql
 * mbstring
 * Curl module
 * pcntl (make sure that pcntl is not disabled in your php.ini)
 * posix
* MySQL >= 5.5.3 (>= 5.6 if you would like to be able to search on GEO bounding polygon)
* Functioning sendmail binary for mail reports

### Database setup

Create a MySQL database and a database user to access it. E.g. `CREATE DATABASE IF NOT EXISTS twittercapture DEFAULT CHARACTER SET utf8mb4 DEFAULT COLLATE utf8mb4_unicode_ci;`

The database user will need the following privileges on the database: `CREATE, DROP, LOCK TABLES, ALTER, DELETE, INDEX, INSERT, SELECT,UPDATE,CREATE TEMPORARY TABLES`

### Config

Modify config.php to reflect your setup, after copying a template file `cp dmi-tcat/config.php.example dmi-tcat/config.php`
* fill in your mysql database credentials
* Choose a capture role. DMI-TCAT allows you to 'track' tweets based on a set of keywords, 'follow' users based on a set of user ids, or retrieve a 'one percent' sample from the Twitter API. As Twitter only allows you to connect to either one of them for any given IP address, and as most machines only have one IP address, you will have to choose either 'track', 'follow', or 'onepercent' and define that in CAPTUREROLES.
* Insert your OAuth API key from Twitter. 
  * If you don't have one already, create a Twitter application on https://dev.twitter.com/apps/new
  * From the API Keys page copy the "API key" and "API secret" into the place in the code marked with `$twitter_consumer_key` and `$twitter_consumer_secret` (in the right block, see just below)
  * Create an access token and copy the "access token" and "access token secret" into the place in this code marked with `$twitter_user_token and $twitter_user_secret` (in the right block, see just below)
  * If you chose 'track', insert your OAuth API keys from twitter in the code block just below `if (!defined('CAPTURE') || !strcmp(CAPTURE, "track")) {`
  * If you chose 'follow', insert your OAuth API keys from twitter in the code block just below `} elseif(!strcmp(CAPTURE, "follow")) {`
  * If you chose 'onepercent', insert your OAuth API keys from twitter in the code block just below `} elseif(!strcmp(CAPTURE, "onepercent")) {`
* make sure your file root (BASE_FILE) and root URL (BASE_URL) are set correct
* Go over the other variables in the script and give them sensible values for your setup (e.g. in some cases, the "PHP_CLI" variable needs to be changed to the location of the PHP binary on your installation).

Create the cache dir for exports and make it writeable for the web server, e.g.:

    mkdir dmi-tcat/analysis/cache; chown www-data dmi-tcat/analysis/cache; chmod 755 dmi-tcat/analysis/cache;

Create the capture log dir and set the appropriate permissions:

    mkdir dmi-tcat/logs; chown www-data dmi-tcat/logs; chmod 755 dmi-tcat/logs;

Create the proc dir and set the appropriate permissions:

    mkdir dmi-tcat/proc; chown www-data dmi-tcat/proc; chmod 755 dmi-tcat/proc;

Optional: if you want to run the [capture scripts](#test-the-capturing-scripts) as a different user than the one you are currently logged in as, you'll have to change write permissions for the logs and proc dir. E.g.:

    sudo chown differentuser dmi-tcat/logs
    sudo chown differentuser dmi-tcat/proc

### Authentication and access

DMI-TCAT has two main interfaces: the query manager (http://youserver.tld/capture/) and the analysis interface (http://yourserver.tld/analysis/).

Note that the query manager is accessible via the Web and that [Twitter's TOS](https://dev.twitter.com/terms/api-terms) do not allow you to provide exports of Twitter content as a service. We therefore strongly recommend that you restrict who can access your DMI-TCAT's capture and analysis interfaces. The simplest way to do so for the Apache web server is via [htaccess authentication](http://www.htaccesstools.com/htaccess-authentication/).

We recommend that you create two types of users who can access DMI-TCAT's web interface: one for access of the analysis part (e.g. a user called tcat), and one for the person in charge of modifying query bins (e.g. a user called admin).

On Ubuntu you can do something like:

    sudo htpasswd /etc/apache2/passwords tcat
    sudo htpasswd /etc/apache2/passwords admin

Here is an example apache config to go along with it:

    <Directory /var/www/dmi-tcat/>
        # make sure directory lists are not possible
        Options -Indexes
        # basic authentication
        AuthType Basic
        AuthName "Log in to DMI-TCAT"
        AuthBasicProvider file
        AuthUserFile /etc/apache2/passwords 
        Require user admin tcat 
        DirectoryIndex index.html index.php
        # some directories and files should not be accessible via the web, make sure to enable mod_rewrite
        RewriteEngine on
        RewriteRule ^(cli|helpers|import|logs|proc|config.php|capture/common|capture/klout|capture/pos|capture/search|capture/stream|/capture/user) - [F,L,NC]
    </Directory>

Don't forget to restart your web server, e.g.: `sudo service apache2 graceful`

### Create your first query bin

You can manage which tweets are captured through BASE_URL/capture/index.php (please note that you may not be able to access this file if ADMIN_USER in config.php is not empty and htaccess not yet set up - to test, clear ADMIN_USER). Depending on the CAPTURE_ROLES defined in config.php you will be able to 'track' tweets based on a set of keywords, 'follow' users based on a set of user ids, or retrieve a 'one percent' sample from the Twitter API. See [what is a query bin and how can i formulate queries](https://github.com/digitalmethodsinitiative/dmi-tcat/wiki/FAQ#what-is-a-query-bin-and-how-can-i-formulate-queries) in the [FAQ](FAQ) for an explanation of the different types of queries you can make.

Before going to the next step, make sure that you created at least one query bin.

### Test the capturing scripts

Now you are ready to test things. Go to `dmi-tcat/capture/stream` and run `php dmitcat_track.php`, `php dmitcat_follow.php`, or `php dmitcat_onepercent.php`, depending on what you defined in CAPTUREROLES. If no errors are returned, press `ctrl-c` and run `php controller.php`. 

Check the logs to see whether anything unusual has happened. Go to `dmi-tcat/logs` and run `tail *log`. Inspect it for errors. If no error is found, you you are ready to install the crontab.

Refer to the list of [common problems](#commonproblems) if you notice any error messages.

### Install crontab

DMI-TCAT uses a crontab to regularly check whether your capturing script is still inserting data; controller.php will check each minute whether the capture scripts are still up and running.

Use the command `crontab -e` to edit the crontab. Make sure you edit the crontab as the user (-u username) for which you made `dmi-tcat/logs`, `dmi-tcat/proc` and `dmi-tcat/analysis/cache` writeable (for example: www-data).

Add the following line at the end of the file.

`* * * * * (cd /var/www/dmi-tcat/capture/stream/; php controller.php)`

Make sure /var/www/dmi-tcat reflects your install location

### Expand URLs

Many URLs in Twitter are shortened. In order to find the end point of a shortened URL we have made a Python script which parallelizes url following. 

First you'll have to make sure that you have the right Python modules:
```
# example for Debian based systems:
sudo apt-get install libevent-dev
sudo apt-get install python-all-dev
sudo apt-get install python-mysqldb
sudo sudo apt-get install python-setuptools
easy_install greenlet
easy_install gevent 
sudo pip install requests
```
Then you can try out the script:
```
cd /var/www/dmi-tcat/helpers/; python urlexpand.py
```
When the script runs without import errors, kill it, and install a crontab which calls the script each hour:
```0 * * * * (cd /var/www/dmi-tcat/helpers; sh urlexpand.sh)``` 
(Make sure that /var/www/dmi-tcat reflects the location of your tcat installation).

### Log rotation (optional)

If you are an administrator on a Linux distribution, rotating your log files automatically is easy. As root, put the following in /etc/logrotate.d/dmi-tcat

    /var/www/dmi-tcat/logs/controller.log /var/www/dmi-tcat/logs/track.error.log /var/www/dmi-tcat/logs/follow.error.log /var/www/dmi-tcat/logs/onepercent.error.log  
    { 
     weekly  
     rotate 8  
     compress  
     delaycompress  
     missingok  
     ifempty  
     create 644 www-data www-data  
    }

Please make sure the paths are correct, and make sure that www-data www-data is replaced by the correct user and group owner of the logs directory.

### Capturing GEO-located Tweets using TCAT

To track Tweets by locations with TCAT, there are some additional requirements.
Download the following package, either through your OS' packaging system, or directly from their website:

[Geos](http://trac.osgeo.org/geos/ "Geos") _with_ the build option to create a PHP module (--enable-php). Your OS package may not have selected this build option by default, in which case you will need to build GEOS from source yourself.

(For Debian and Ubuntu users, the desired package is now available in Jessie and is called: php5-geos.)

If you've build the package from source, you must edit your php.ini and add a new line:

    extension=geos.so

After you have installed GEOS, restart your webserver and you should've met the requirements.
You should see the following line appear in logs/track.error.log after the tracking process has started:

    geoPHP library is fully functional

If it is not working (yet), __remove your geobin while fixing the issue__, because TCAT will refuse to track any Tweets otherwise.

In order to do polygonal searches on geobins through the analysis panel, you will need a MySQL server which supports these queries. Only MySQL server &gt;= 5.6.1 supports these queries.

You can start tracking GEO located Tweets if you have defined 'track' in your CAPTUREROLES in config.php (which is the default setting).
Head to the admin panel of TCAT, create a new bin with type 'geo track'. You should see a form with an option to define one or more 'bounding boxes'. These boxes are quadrilaterals on the world map signifying the areas and locations you would wish to track Tweets from. Please read the instructions below that form for more details.

### <a name="commonproblems"></a>Common problems

If a normal connection to Twitter cannot be established, our application will display the server response in the log file. Please study it carefully because it will hint to a solution.

#### 401 unauthorized header in server reply

This usually signifies incorrect credentials. Make sure you have edited config.php correctly and filled in the four neccessary authentication parameters in the section of the script you are running (track, follow or onepercent).

#### 'error' => 'error:14077410:SSL routines:SSL23_GET_SERVER_HELLO:sslv3 alert handshake failure'

If you see this cryptic looking message, it means your PHP installation does not accept the Twitter method of encrypting traffic. You are probably running this tool on Mac OS and using the Macports version of PHP. You will need to add a line of source code to work around this problem. See this [issue](https://github.com/digitalmethodsinitiative/dmi-tcat/issues/8#issuecomment-37349887) for more information.