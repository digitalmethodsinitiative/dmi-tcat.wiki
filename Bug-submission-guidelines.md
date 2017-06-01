## Before submitting bugs, please read the following instructions

They are very important for your questions and issues to be resolved timely, or at all. We are happy to improve DMI-TCAT, but are not a helpdesk. We cannot answer questions which are not directly related to TCAT.

## Are you sure this is a bug?

If your question is related to the interface or to the analysis & capture functions, please read the [FAQ](https://github.com/digitalmethodsinitiative/dmi-tcat/wiki/FAQ) first.

## Are you sure this is not an open issue?

Some bugs are known, some feature requests have already been made. Please browse or search the existing issues first.

## Are you sure you are using the most recent TCAT version?

Your bug may have already been fixed in the most recent version of TCAT. Follow the instructions on the [upgrade page](https://github.com/digitalmethodsinitiative/dmi-tcat/wiki/Upgrading-TCAT) to ensure you have the latest TCAT version. Do not forget to run the database upgrade script in common/upgrade.php as well.

## Is your server functioning properly? 

Most of the time, a server error causes TCAT malfunctions. There are too many causes to enumerate, but we ask users to verify this as much as possible. Inspect at least `/var/logs/mysql/error.log`, the kernel log (using the `dmesg` command as root) and `/var/log/syslog` before submitting a bug report. If these log files contain errors, or if you recently experienced a server crash, it is very likely your problem is not caused by a bug inside TCAT itself.

Before filing an issue, perform the following diagnostics:

 * Is your MySQL server running normally? Inspect `/var/logs/mysql/errror.log`. If you see any messages on crashed tables, read MySQL's instruction on [repairing](https://dev.mysql.com/doc/refman/5.7/en/rebuilding-tables.html) tables.

 * Has your server run out of disk space (use Linux command: `df -h` to investigate this)? Obviously, TCAT will fail completely when your disk space has ran out. Once you freed up disk space, restart mysql and apache and inspect whether any mysql tables have crashed.

 * Do you have sufficient memory? Your system logs and/or the Apache2 error logs (`/var/logs/apache2/error.log`) may contain messages about memory exhaustion. Reduce your query bin sizes or add memory to your machine when you encounter such a message.

 * Is your system clock time correct? The Twitter API denies requests from machines which have an improperly configured clock. Check the date with the `date` command. To sync the server time automatically, follow the instructions [here](https://help.ubuntu.com/lts/serverguide/NTP.html) - from the section 'installation' onwards.

## How to file an issue

When you file a bug report, please include the following information:

* a clear description of the problem, i.e. what you expected and what you got
* the final fragment of Apache log file: `/var/logs/apache2/error.log`
* the final fragments of _all_ log files in the following directory: `/var/www/dmi-tcat/logs/`
* when applicable, a screenshot which shows the unexpected output in the browser
* what server OS are your running? (Debian/Ubuntu/CentOS ..)?
* what version of PHP are you using?
* what is your TCAT version (`cd /var/www/dmi-tcat/ && (git log | head -n 1)`)
* what is your TCAT branch (`cd /var/www/dmi-tcat/ && (git branch | grep '*')`)

The directories mentioned above are the Debian/Ubuntu defaults, but they may vary per operating systems and installation.

Do **not** include personal credentials, such as usernames, passwords, URLs or Twitter API keys in the information you attach! Sometimes the **log files** may include information you shouldn't share, therefore, it is important you read through them.

Studying the log files may also help you identify the problem by yourself.