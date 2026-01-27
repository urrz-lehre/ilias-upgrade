# ILIAS Update
This repository contains files that describe a ILIAS update using Docker containers.

# Installation
This project requires docker, docker-compose and git. Make sure these packages are installed on your machine before continuing.

First, clone this repository:

```sh
git clone https://gitlab.uni-regensburg.de/epruefung/ilias-update.git
cd ilias-update/
```

Finally, create a new GitLab Personal Access Token [here](https://gitlab.uni-regensburg.de/-/user_settings/personal_access_tokens). This token will then be used to log in to Docker in order to utilize our GitLab Container registry. The only scope this token requires is the `read_registry` scope.

```sh
$ docker login container.gitlab.uni-regensburg.de

Username: (any)
Password: (your personal access token)
```

# Getting started
In order to utilize this project for updating files pertaining to a pre-existing ILIAS installation, the following needs to be done:

1. Generate a database dump

2. Copy all relevant files

This project assumes the following:

- your ILIAS code is located at `/var/www/html/`
- your ILIAS files are located at `/var/www/files`
- the URL of your ILIAS instance is `http://localhost:8080`
- the database host of your ILIAS installation is `mariadb`.

In order to fulfill these assumptions, copy your relevant files to the `data` folder within this repository (`data/ilias` maps to `/var/www` for the ILIAS containers).
Changes might be required in `ilias.ini.php` and `client.ini.php`.

# Running an update
The purpose of this repository is to provide an update path from ILIAS 7 to ILIAS 10. The relevant docker images therefore are:

- `container.gitlab.uni-regensburg.de/epruefung/sheriff:ilias7` (ILIAS 7)
- `container.gitlab.uni-regensburg.de/epurefung/sheriff:ilias8` (ILIAS 8)
- `container.gitlab.uni-regensburg.de/epruefung/sheriff:v1.3.0` (ILIAS 9)
- `container.gitlab.uni-regensburg.de/epruefung/sheriff:v2.0.0` (ILIAS 10)

The `docker-compose.yaml` here is set up so that one needs to specify the appropriate ILIAS image to use using the `ILIAS_TAG` environment variable, e.g.:

```sh
ILIAS_TAG=ilias7 docker compose up
```
