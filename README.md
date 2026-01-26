# ILIAS Update

This repository contains files that describe a ILIAS update using Docker containers.

# Prerequisites

First, clone this repository:

```sh
git clone https://gitlab.uni-regensburg.de/epruefung/ilias-update.git
cd ilias-update/
```

Next, we will need to prepare an appropriate file tree for the container(s) to use.
This can be accomplished using the following two commands:

```sh
mkdir -p data/ilias/html
mkdir -p data/mariadb
```

Your directory filetree should now look like this:

```
.
├── conf
│   └── ...
├── data
│   ├── ilias
│   │   └── html
│   └── mariadb
└── ...
```

Next, if you want to update from an earlier version of ILIAS onto ILIAS 7, make sure you copy the folder contents
of `/var/www` into `data/ilias` and copy the contents of `/var/lib/mysql` into `data/mariadb`.


Finally, create a new GitLab Personal Access Token [here](https://gitlab.uni-regensburg.de/-/user_settings/personal_access_tokens).
This token will then be used to log in to Docker in order to utilize our GitLab Container registry. The only scope this token
requires is the `read_registry` scope.

```sh
$ docker login container.gitlab.uni-regensburg.de

Username: (any)
Password: (your personal access token)
```

# Initial installation

This step is only necessary if you do not have files

```sh
docker compose exec -it ilias bash

cd /var/www/html

php setup/setup.php install /config.json
```


# Running an update

The purpose of this repository is to provide an update path from ILIAS 7 to ILIAS 10. The relevant docker images therefore are:

- `container.gitlab.uni-regensburg.de/epruefung/sheriff:ilias7` (ILIAS 7)
- `container.gitlab.uni-regensburg.de/epurefung/sheriff:ilias8` (ILIAS 8)
- `container.gitlab.uni-regensburg.de/epruefung/sheriff:v1.3.0` (ILIAS 9)
- `container.gitlab.uni-regensburg.de/epruefung/sheriff:v2.0.0` (ILIAS 10)

The `docker-compose.yaml` here is set up so that one needs to specify the appropriate ILIAS image to use using the `ILIAS_TAG`
environment variable, e.g.:

```sh
ILIAS_TAG=ilias7 docker compose up
```

# Initial setup

If you already have

Once ILIAS is running initially, you will need to go into the container (`docker compose exec -it ilias bash`) and run the
following commands:

```sh
cd /var/www/html

php setup/setup.php install /config.json

cd /var/www
chown -R www-data:www-data *
```

ILIAS will now be up and running on `http://localhost:8080`.


