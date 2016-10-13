## Clone the site repository

All your project repositories must live in the same parent directory. By
default, we assume `~/Sites`. If you keep your project repos somewhere else,
open `local.config.yml` and add these lines, replacing `/path/to/project/repos`
with the path to your project repos:
```
# Specify the path to my sites.
sites_path: '/path/to/project/repos'
```
Moreover, the project folder names must match those specified in the list of
`sites` in `config.yml`. E.g., `dent` for UCSF Dental Center and `ucsf` for
University of California San Francisco. Two extra sites - `seven` and `eight` -
are available so you may run vanilla installs of Drupal 7 and 8, useful for
testing contrib modules, etc.

For all sites except UCSF, we assume that the Drupal root lives at the repo
root (i.e., there is no "docroot" or equivalent parent folder). This can be
changed in the future; if your Drupal root lives in a subdirectory of the repo,
please submit an issue to this project with details.

## Configure `settings.php`

_Note that for most Pantheon sites, this `settings.php` configuration is
already complete._

1.  On multisites, look for `settings.php` inside the appropriate `sites`
    directory, e.g., `nursing.usfi.edu`. For regular sites, use the one in
    `sites/default`.

1.  Add a line at the bottom to conditionally load a local settings file
    (`settings.local.php`). The condition that you use depends on your hosting
    provider. On Pantheon and Acquia, we can simply check for the existence of
    an environment variable, `PANTHEON_ENVIRONMENT` and `AH_SITE_ENVIRONMENT`,
    respectively:

    ```
    if (!defined('AH_SITE_ENVIRONMENT') && file_exists(__DIR__ . '/settings.local.php'));
      include 'settings.local.php';
    }
    ```

1.  If it doesn't already exist, create a `settings.local.php` inside your
    `sites` directory.

1.  Add the following code to it, replacing `<site>_drupalvm` with the
    appropriate database name for your site. The list of databases can be found
    on your [Drupal VM dashboard](http://dashboard.dvm).

    ```
    <?php

    /**
     * @file
     * Database and other configuration for local development.
     */

    $databases['default']['default'] = array(
      'driver' => 'mysql',
      'database' => '<site>_drupalvm',
      'username' => 'drupal',
      'password' => 'drupal',
      'host' => 'localhost',
      'prefix' => '',
    );
    ```

## Import the database

Once `settings.php` is configured for the site, you can import a database dump
to it. Obtain the database dump by whatever means (e.g., Acquia/Pantheon site
dashboard) and import it via Drush,
[Adminer](http://adminer.dvm?username=root), [Sequel
Pro](https://www.sequelpro.com/) (OS X only), or the database tool of your
choice. Drush aliases can be found on your [Drupal VM
dashboard](http://dashboard.dvm). Remember that exports from Pantheon come
gzipped and must be decompressed before importing with Drush.

```
drush @drupalvm.<site>.dvm sqlc < /path/to/dump.sql
```

## Updating

When we add new sites or make other changes to the Drupal VM configuration,
pull them in via `git`.
```
cd ~/.drupalvm
git fetch
git rebase
```
To make the changes take effect, a call to `vagrant provision` usually does the
trick. For major changes, you may need to `vagrant destroy` your VM and start
over, but this wipes out your databases and takes a long time to rebuild.
Combine the `provision` with a `reload` (reboot) for maximum efficacy:
```
vagrant reload --provision
```
