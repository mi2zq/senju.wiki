# First

Making `~/.senju` directory.

    $ mkdir ~/.senju

or `$ senju init`.

# Credentials

Edit `~/.senju/credentials`.

```
<type>: <access token>
```

type is `github`, `gitlab`, or `trello`.

### Projects

Edit `~/.senju/projects`.

```
<project name>:
  repo: <team/repository>
  type: <repository type>
```

or interactively `$ senju add <name>`.

## Usage

All repository issues.

    $ senju

Repository issues.

    $ senju <repository alias> [issues]
