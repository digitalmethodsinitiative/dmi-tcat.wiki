# Change Log


## 2016-07-27 - commit [#993f4fd](https://github.com/digitalmethodsinitiative/dmi-tcat/commit/993f4fd334bc38b25aeebbf21dae142bf05d5426)

### Added

- REST API for purging existing bins from tweets
- Command-line interface to REST API

## 2016-06-14 - commit [#1ec0169](https://github.com/digitalmethodsinitiative/dmi-tcat/commit/1ec0169e997916817758eb8578f6162cdf72f339)

This commit is a rather significant improvement with many code changes. In order to upgrade to this commit a sudo command will need to be performed separately (the upgrade script will notify you about this). The table containing rate limit and gap data will be rebuild. Also, a new table will be created for logging the link between query bin ids, tweet ids, and phrase ids captured for that bin.

### Added

- Rate limit and gap data can now be exported from the front-end

### Fixed

- Bug #197 - Timezone handling needs to be done consistently and correctly
- Bug #168 - Rebuild rate limit and gap tables for gauge measurement

## Start of change log

- This change log will summarize important new features and bug fixes in TCAT in a (somewhat) human readable way.