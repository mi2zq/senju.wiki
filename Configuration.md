## First

Making `~/.senju` directory.

    $ mkdir ~/.senju

or `$ senju init`.

## Add Credentials

Edit `~/.senju/credentials`.

```
<type>: <access token>
```

type is `github`, `gitlab`, or `trello`.

## Add Projects

Edit `~/.senju/projects`.

```
<project name>:
  repo: <team/repository>
  type: <credential name>
```

or interactively `$ senju add <name>` command.