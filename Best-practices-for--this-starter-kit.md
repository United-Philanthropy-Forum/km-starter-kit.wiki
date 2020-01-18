This starter kit should contain as few items as possible. For this reason, the files we want as part of this repo are explicitly allowed in the `.gitignore`.

Each file in this starter kit should be treated as something an individual site that clones it might overwrite.

This repository should never contain a composer.lock file.

This repository is based on https://github.com/drupal/recommended-project and updates to that composer.json file can be maintained.

It was initially built using the command:

```
composer create-project drupal/recommended-project km-starter-kit -n
```

[as recommended in the documentation](https://www.drupal.org/docs/develop/using-composer/starting-a-site-using-drupal-composer-project-templates).