If you're updating this starter kit and want to test that everything still works, the formula to create a project from a branch is:

## One time:
* Make sure your composer knows about this private repo:

  ```
  composer config -g repositories.United-Philanthropy-Forum/km-starter-kit git git@github.com:United-Philanthropy-Forum/km-starter-kit
  ```

* Set the default branch on new repos you create to "main"

  ```
  git config --global init.defaultBranch main
  ```

## Each time:
* Make sure you're running the correct version of php on your machine. You can get that by looking at the "php" version on https://github.com/United-Philanthropy-Forum/km-collaborative/blob/main/assets/pantheon.yml

* Build a new site using the branch:
  ```
  terminus build:project:create --team='United Philanthropy Forum' --org='United-Philanthropy-Forum' --visibility='private' --stability=dev "united-philanthropy-forum/km-starter-kit:dev-[the-branch]"  [the-new-project]
  ```
