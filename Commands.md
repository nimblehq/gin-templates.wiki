## Background

This project is using [Cookiecutter](https://github.com/cookiecutter/cookiecutter) to generate the project from the template on the `main` branch by default. However, the project can be also generated from another branch.

## Usage

Create a project using the template on a specific branch.

```
nimble-gin -b {branch_name} create
```

Run test using the template on a specific branch.

```
BRANCH={branch_name} make test
```