After following the Readme instructions for initializing a new site, you should have the following:

1. A Github repo for your new Drupal site, with working circle configs, pulling in the km_collaborative profile via composer.
2. A Pantheon site that can be updated by pushing changes to your Github repository's "main" branch.
3. You can generate multidevs on your Pantheon instance by opening Pull Requests in Github targeting your "main" branch.
4. The Pantheon "dev" environment should have a working Drupal installation containing very few KMC features.

With that scaffold, you need to take some addition steps to get the site ready for development. The first of those are covered in the Readme under "Initial site setup". After you have followed those stops, you should have a local copy of the site with the base KMC configuration installed, and have that version of the site uploaded to Pantheon's "dev" environment.

### More site setup

1. Initialize the "Test" and "Live" salesforce environments. Establish which one will hold the definitive Database -- this is where any content staging should take place. "Live" is recommended.
2. 

### Developer setup
ThinkShout has some automation tools they use for site development. You are welcome to use these, but non-ThinkShout orgs or developers may not want to complicate their lives by using these. In that case, the "traditional" setup steps should be followed.

#### Traditonal
- [ ] Edit `web/site/default/example.settings.local.php` by uncommenting the database configuration at the end, and populating it with your own database & hash_salt details. This way, new developers setting up the site can copy this to "settings.local.php" to get database connectivity.

#### ThinkShout style
Set up Robo install automation:
- [ ] Require-dev the TS robo utilities: `composer require thinkshout/robo-drupal —dev`
- [ ] Initialized `load.environment.php`:
```
<?php

/**
 * This file is included very early. See autoload.files in composer.json and
 * https://getcomposer.org/doc/04-schema.md#files
 */

use Dotenv\Dotenv;

/**
 * Load any .env file. See /.env.example.
 *
 * Drupal has no official method for loading environment variables and uses
 * getenv() in some places.
 */
$dotenv = Dotenv::createUnsafeImmutable(__DIR__);
$dotenv->safeLoad();
```
- [ ] `robo init` to create an `.env.dist` file. Populate these keys:
```
TERMINUS_SITE="pantheonsitename"
TS_WEB_ROOT=web
TS_HASH_SALT="site hash salt from initial installation (check settings.php)"
DRUSH_OPTIONS_URI="https://web.GITHUBREPONAME.localhost"
```
- [ ] `robo configure`
- [ ] Add to composer.json the autoloading of `load.environment.php`:
```yml
    "autoload-dev": {
        "files": ["load.environment.php"]
    },
```
- [ ] Removed the end of “example.settings.local.php” that includes manual-database config stuff, now handled by dotenv/robo. 

-----



- Visit configuration -> development -> configuration sync -> export and download an archive of the installation
- Create a backup of the pantheon database and download it for your local setup
- Setup the site. Extract the configuration archive into "../config" or where-ever you are going to install your configuration.
- Add dev modules: `composer require drupal/config_suite drupal/console drupal/drupal-extension drupal/stage_file_proxy cweagans/composer-patches --dev`
- Initialize `web/sites/default/services.config.yml` by copying `web/sites/default/example.services.config.yml`
- Enable the config_suite and config_split modules. Create a split that makes config_suite (and any other dev modules you want) only enable locally.