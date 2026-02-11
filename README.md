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

```sh
sudo mysqldump --system=all -u USERNAME -p DATABASE >> ilias.sql
```

Make sure to replace `USERNAME` and `DATABASE` with the appropriate values. You will be prompted for the password belonging to `USERNAME`.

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
- `container.gitlab.uni-regensburg.de/epruefung/sheriff:v1.3.2` (ILIAS 9)
- `container.gitlab.uni-regensburg.de/epruefung/sheriff:v2.0.2` (ILIAS 10)

The `docker-compose.yaml` here is set up so that one needs to specify the appropriate ILIAS image to use using the `ILIAS_TAG` environment variable, e.g.:

```sh
ILIAS_TAG=ilias7 docker compose up
```

# Completing the update
Once all of the updates have been run, you want to extract everything from the container volumes and move it back onto your productive machine. The following steps need to be taken in order to accomplish this:

1. Create a database dump

In order to create a database dump from within the container, first enter the container using

```sh
docker compose exec -it mariadb bash
```

Then, from within the container, run the following command in order to create a database dump at a convenient location:

```sh
mariadb-dump -u USERNAME -p DATABASE > /mnt/tmp/mariadb.sql
```

Make sure to replace `USERNAME` and `DATABASE` with the appropriate values. You will be prompted for the password belonging to `USERNAME`.

Once this has completed, you can exit the container:

```sh
exit
```

The database dump is now located at `./mnt/mariadb/mariadb.sql`. This can then be fed into your productive MariaDB/MySQL instance. **Make sure you've backed up the data there beforehand!**

2. Move ILIAS data

The ILIAS data is located at `./data/ilias`, split into two directories (`html` and `files`). These directories can be moved to their appropriate location.
Make sure to adjust `ilias.ini.php` and `client.ini.php` accordingly!


# Troubleshooting

This section contains solutions for issues we ran across during the trial phase of this project.

## Duplicate primary key when upgrading from ILIAS 9 to ILIAS 10

With ILIAS 10, the `tst_addtime` table was massively overhauled. Instead of storing the id of the `tst_active` entry (`tst_addtime.active_fi`), it now stores the user id (`tst_addtime.user_fi`) and test id (`tst_addtime.test_fi`) directly. These values are retrieved by fetching them from `tst_active`. However, if this fails, the updater instead simply inserts `0` for the values that it could not find.

When then trying to set both `user_fi` and `test_fi` as foreign keys, this could lead to collisions.

If you run into this issue, simply enter the mariadb container (substituting `USERNAME` and `DATABASE` for your correct values, you will be prompted for the password authenticating `USERNAME`):

```sh
docker compose exec -it mariadb mariadb -u USERNAME -p DATABASE
```

Then, run the following queries:

```sql
-- examine the extent of the damage using these two commands:
SELECT COUNT(*) FROM tst_addtime;
SELECT COUNT(*) FROM tst_addtime WHERE user_fi = '0' OR test_fi = '0';

-- if acceptable, delete the offending entries
DELETE FROM tst_addtime WHERE user_fi = '0' OR test_fi = '0';
```

While this does (irreversably) delete data, we found that this issue affected 29 out of 1355 entries, with these entries being over 6 months old.
