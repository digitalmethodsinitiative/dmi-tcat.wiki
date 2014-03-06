Installation has been tested on Linux and OSX.

### Get the code

Download the zip from https://github.com/digitalmethodsinitiative/dmi-tcat/archive/master.zip or clone the GIT repository into your web directory: `git clone git@github.com:digitalmethodsinitiative/dmi-tcat.git`

### Prerequisites

While capturing Twitter data from the streaming API does not need a lot of resources, the analysis of larger datasets (> 1 million tweets) can get very slow. We strongly recommend using an SSD for database storage. Adding RAM and optimising the mysql configuration can also boost speed significantly. (@todo: include my.cnf example)

**Software**
* PHP >= 5.3 (also needs to be callable from the command line)
* PHP Curl module
* MySQL
* Functioning sendmail binary for mail reports

### Database setup

Create a MySQL database and a user to access the database.

The user will need the following privileges on the database: CREATE, DROP, LOCK TABLES, ALTER, DELETE, INDEX, INSERT, SELECT,UPDATE,CREATE TEMPORARY TABLE

### Config

Modify config.php to reflect your setup, after copying a template file `cp dmi-tcat/config.php.example dmi-tcat/config.php`
* fill in your mysql database credentials
 * In your mysql run the following command to create a database `CREATE DATABASE twittercapture DEFAULT CHARSET utf8;`
 * Make sure the user has the rights to create new tables within the specified database
* Choose a capture role. DMI-TCAT allows you to 'track' tweets based on a set of keywords, 'follow' users based on a set of user ids, or retrieve a 'one percent' sample from the Twitter API. As Twitter only allows you to connect to either one of them for any given IP address, and as most machines only have one IP address, you will have to choose either 'track', 'follow', or 'onepercent' and define that in CAPTUREROLES.
* Insert your OAuth API key from Twitter. 
  * If you don't have one already, create a Twitter application on https://dev.twitter.com/apps/new
  * From the application details page copy the consumer key and consumer secret into the place in the code marked with `$twitter_consumer_key` and `$twitter_consumer_secret`
  * Create an access token and copy the access token and access token secret into the place in this code marked with `$twitter_user_token and $twitter_user_secret`
  * If you chose 'track', insert your OAuth API key from twitter in the code block just below `if (!defined('CAPTURE') || !strcmp(CAPTURE, "track")) {`
  * If you chose 'follow', insert your OAuth API key from twitter in the code block just below `} elseif(!strcmp(CAPTURE, "follow")) {`
  * If you chose 'onepercent', insert your OAuth API key from twitter in the code block just below `} elseif(!strcmp(CAPTURE, "onepercent")) {`
* make sure your file root (BASE_FILE) and root URL (BASE_URL) are set correct
* Go over the other variables in the script and give them sensible values for your setup.

Make analysis cache dir and make it writable by web server
`mkdir dmi-tcat/analysis/cache; chmod 777 dmi-tcat/analysis/cache;`

Make capture log dir writeable by web server
`chmod 777 dmi-tcat/logs`

Make proc dir writeable by web server
`chmod 777 dmi-tcat/proc`

### Authentication and access

Note that [Twitter's TOS](https://dev.twitter.com/terms/api-terms) do not allow you to provide exports of Twitter content as a service. We therefor strongly recommend that you restrict who can access your DMI-TCAT's web interface. The simplest way to do so for the Apache web server is via [htaccess authentication](http://www.htaccesstools.com/htaccess-authentication/).

We recommend that you create two types of users: one for access of the analysis part (e.g. a user called tcat), and one for the person in charge of modifying query bins (e.g. a user called admin).

Here is an example apache config:

    <Directory /var/www/dmi-tcat/>
        # make sure directory lists are not possible
        Options -Indexes
        # basic authentication
        AuthType Basic
        AuthName "Restricted Files"
        AuthBasicProvider file
        AuthUserFile /etc/apache2/passwords # change this to the location of your password file generated with htpasswd
        Require user admin tcat # change admin by what you defined as ADMIN_USER in config.php, change tcat to whatever user you specified in the previous step
        DirectoryIndex index.html index.php
        # some directories and files should not be accessible via the web
        RewriteEngine on
        RewriteRule ^(cli|helpers|import|logs|proc|config.php|capture/common|capture/klout|capture/pos|capture/search|capture/stream|/capture/user) - [F,L,NC]
    </Directory>

### Capturing tweets

You can manage what is captured through BASE_URL/capture/index.php. Depending on the CAPTURE_ROLES defined in config.php you will be able to 'track' tweets based on a set of keywords, 'follow' users based on a set of user ids, or retrieve a 'one percent' sample from the Twitter API. See [What is a query bin and how can i formulate queries](https://github.com/digitalmethodsinitiative/dmi-tcat/wiki/FAQ#wiki-what-is-a-query-bin-and-how-can-i-formulate-queries) in the [FAQ](https://github.com/digitalmethodsinitiative/dmi-tcat/wiki/FAQ) for an explanation of the different types of queries you can make.

Before going to the next step, make sure that you created at least one query bin.

### Run stream

Now you are ready to test things. 

Creating a new bin in the previous step should have started either track.php, follow.php or onepercent.php on your machine. You can verify whether the script is running through the following commando: `ps aux | grep php`. If one of the scripts is listed, you can skip the next paragraph.

Go to dmi-tcat/capture/stream and run track.php, follow.php, or onepercent.php depending on what you defined in CAPTUREROLES. See which error is returned and fix it.

Check the logs to see whether anything unusual has happened. Go to dmi-tcat/logs and run `tail *log`. Inspect it for errors. If no error is found, you you are ready to install the crontab.

A crontab is used to regularly check whether your capturing script is still inserting data (controller.php will check each minute whether the capture scripts are still up and running).

Use the command `crontab -e` to edit the crontab.

Add the next line add the end of the file.

`* * * * * (cd /var/www/dmi-tcat/capture/stream/; php controller.php)`
Make sure /var/www/dmi-tcat reflects your install location

### Expand URLs

Many URLs in Twitter are shortened. In order to find the end point of a shortened URL, Eelke Hermens has made a Python script which parallelizes url expansion. To use the script, edit dmi-tcat/helpers/urlexpand.py and fill in the database credentials in the line starting with db = MYSQLdb.connect. Try it out first and when it works you can install a crontab which finds the shortened URLs each hour and expands them:
`0 * * * * (cd /var/www/dmi-tcat/helpers; sh urlexpand.sh)` Make sure /var/www/dmi-tcat reflects your install location

For this to work, you will need the Python modules gevent, greenlet and mysqldb installed.

### Log rotation

If you are an administrator on a Linux distribution, rotating your log files automatically is easy. As root, put the following in /etc/logrotate.d/tcat

    /var/www/logs/controller.log /var/www/logs/track.log /var/www/logs/follow.log /var/www/logs/onepercent.log  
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