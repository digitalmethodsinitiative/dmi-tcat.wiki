## Before submitting bugs, please read the following instructions

They are very important for your questions and issues to be resolved timely, or at all. We are happy to improve DMI-TCAT, but are not a helpdesk. We cannot answer questions which are not directly related to TCAT. Reading through these guidelines potentially helps you diagnose your issue yourself.

## Are you sure this is a bug?

If your question is related to the interface or to the analysis & capture functions, please read the [FAQ](https://github.com/digitalmethodsinitiative/dmi-tcat/wiki/FAQ) first.

## Are you sure this is not an open issue?

Some bugs are known, some feature requests have already been made. Please browse or search the existing issues first.

## Are you sure you are using the most recent TCAT version?

Your bug may have already been fixed in the most recent version of TCAT. Follow the instructions on the [upgrade page](https://github.com/digitalmethodsinitiative/dmi-tcat/wiki/Upgrading-TCAT) to ensure you have the latest TCAT version. Do not forget to run the database upgrade script in common/upgrade.php as well.

## Is your server functioning properly? 

Most of the time, a server error causes TCAT malfunctions. Did you recently experience a server crash? In that case, your database table may have been corrupted and need a (manual) repair. Inspect at least `/var/logs/mysql/error.log`, the kernel log (using the `dmesg` command as root) and `/var/log/syslog` before submitting a bug report. If these log files contain errors, it is very likely your problem is not caused by a bug inside TCAT itself.

Also, check if your system clock time is correct. The Twitter API denies requests from machines which have an improperly configured clock.

## How to file an issue

When you file a bug report, please include the following information:

* a clear description of the problem, i.e. what you expected and what you got
* the final fragment of Apache log file: `/var/logs/apache2/error.log`
* the final fragments of _all_ log files in the following directory: `/var/www/dmi-tcat/logs/`
* when applicable, a screenshot which shows the unexpected output in the browser

The directories mentioned above are the Debian/Ubuntu defaults, but they may vary per operating systems and installation.

Do **not** include personal credentials, such as usernames, passwords, URLs or Twitter API keys in the information you attach! Sometimes the **log** files may include information you shouldn't share, therefore, it is important you read through them.

Studying the log files may also help you identify the problem by yourself.