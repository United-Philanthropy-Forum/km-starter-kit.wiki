If you're updating this starter kit and want to test that everything still works, the formula to create a project from a branch is:

```
terminus build:project:create --team='United Philanthropy Forum' --org='United-Philanthropy-Forum' --visibility='private' --stability=dev "united-philanthropy-forum/km-starter-kit:dev-[the-branch] --repository='{\"type\":\"git\", \"url\":\"git@github.com:United-Philanthropy-Forum/km-starter-kit\"}'"  [the-new-project]
```
