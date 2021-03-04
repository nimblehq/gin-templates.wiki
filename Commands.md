## Background

The template uses [Cookiecutter](https://github.com/cookiecutter/cookiecutter) to generate a new application project. By default, the `main` branch is used. However, a different branch such as `develop`, can be used.

## Usage

Create a project using the template on a specific branch.

```
nimble-gin -b {branch_name} create
```

Run test using the template on a specific branch.

```
BRANCH={branch_name} make test
```