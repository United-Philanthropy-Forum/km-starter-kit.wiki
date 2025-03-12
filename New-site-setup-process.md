### Initializing a new site
The Readme provides instructions for establing a new site with a Github Repository, Pantheon site, and Circle integration between the two.

Here's a video series walking you through this process in more detail:

0) [Create the project](https://www.loom.com/share/afa0b23696ee49a1993af6e123bf99cb?sid=329437da-bc9d-498d-bd29-cb1888b2e25b)
1) (missing in video) -- Rename the default git branch to "main" in your github repository.
2) [First installation](https://www.loom.com/share/1c1dd066d78047e499c3c72ec6ba81e6?sid=f726c1cd-0e54-4607-ab87-759adaa0656d). -- NOTE: Pantheon database infrastructure is a little old. If your database import fails, manually edit your database in a text file and set all of the `COLLATE=` values to be `COLLATE=utf8mb4_general_ci` using find/replace.
3) [Enabling KMC Modules](https://www.loom.com/share/d67aa811964f4978b35506da9121b58d?sid=0a768820-579e-4962-bc7e-ea3c2addb5c4)
4) [kmc_config_part2 & solr](https://www.loom.com/share/bbf33326c6034dea817babe7e75a5622?sid=58278ba4-08fb-4d41-a3c8-2fca2245856c)
5) [Finishing up](https://www.loom.com/share/5ad5656382bf41388efd6c36254aca7c?sid=b4355a94-ce6f-4705-8644-648376b22580)


After following the Readme instructions (or the videos above) for initializing a new site, you should have the following:

1. A Github repo for your new Drupal site, with working circle configs, pulling in the km_collaborative profile via composer.
2. A Pantheon site that can be updated by pushing changes to your Github repository's "main" branch.
3. You can generate multidevs on your Pantheon instance by opening Pull Requests in Github targeting your "main" branch.
4. The Pantheon "dev" environment should have a working Drupal installation containing very few KMC features.

With that scaffold, you need to take some addition steps to get the site ready for development. The first of those are covered in the Readme under "Initial site setup". After you have followed those stops, you should have a local copy of the site with the base KMC configuration installed, and have that version of the site uploaded to Pantheon's "dev" environment.

### Developer setup
- [ ] Populate the README with links to related dev tools, setup instructions, etc. Basing this on a copy from another recent site build is helpful.
- [ ] Update the informational parts of composer.json (name/description/homepage). Consider adding a "revision" or "version" key in here to track releases -- you can change this after each deployment on the "develop" branch and open a new pr from develop -> main to pull in new feature work to a shared multidev and collect your release features.

ThinkShout has some automation tools they use for site development. You are welcome to use these, but non-ThinkShout orgs or developers may not want to complicate their lives by using these. In that case, the "traditional" setup steps should be followed.

#### Traditional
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
- [ ] Removed the end of “example.settings.local.php” that includes manual-database config stuff, now handled by dotenv. 
- [ ] Copy `web/sites/default/default.services.pantheon.preproduction.yml` to `web/sites/default/services.pantheon.preproduction.yml`

### Initialize your theme
- [ ] Create a new theme at themes/custom/ (a clone of an existing KMC site theme may be a good starting point, or a copy of thinkshout's custom motif theme)
- [ ] Update the compile-code script in composer.json to point to your theme instead of the kmc base theme.
- [ ] Enable your theme, set it as default, and export your configuration to commit that change.
- [ ] Change the "compile-code" script in composer.json to target your theme.

### Install commonly used modules
- Tidy local tasks -- pull the view/edit local task tabs into a pop-out drawer so it doesn't disrupt the page theme. `composer require drupal/tidy_local_tasks`

