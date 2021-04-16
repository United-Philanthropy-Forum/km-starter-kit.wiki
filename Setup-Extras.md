This page contains recommendations for next steps after setting up a new KMC site.

### Config in code
If you want to manage configuration in code, we recommend running the site install on Pantheon first, and exporting that configuration to establish default config.
- terminus drush SITENAME.ENV -- si km_collaborative -y
- terminus drush SITENAME.ENV -- uli
- Visit configuration -> development -> configuration sync -> export and download an archive of the installation
- Create a backup of the pantheon database and download it for your local setup
- Setup the site. Extract the configuration archive into "../config" or where-ever you are going to install your configuration.
- Add dev modules: `composer require drupal/config_suite drupal/console drupal/drupal-extension drupal/stage_file_proxy cweagans/composer-patches --dev`
- Initialize `web/sites/default/services.config.yml` by copying `web/sites/default/example.services.config.yml`
- Enable the config_suite and config_split modules. Create a split that makes config_suite (and any other dev modules you want) only enable locally.