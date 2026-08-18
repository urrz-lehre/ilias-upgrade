# ilias-upgrade
This repository contains configuration files that can be used to perform ILIAS upgrades using
[Docker](https://docker.com). This can dramatically simplify the process, especially when jumping over multiple ILIAS
versions.

# Installation
This project requires `git`, and `docker` to be installed. Make sure these packages are installed on your machine before
continuing.

Furthermore, make sure to log into our private image registry with docker. To do this, you will need a [GitLab Personal
Access Token](https://gitlab.uni-regensburg.de/-/user_settings/personal_access_tokens) with the `read_registry` scope.
You can then use this access token to log in:

```sh
$ docker login container.gitlab.uni-regensburg.de

Username: (any)
Password: (your personal access token)
```

# Usage
To use this repository, you need to clone it first:

```sh
git clone https://gitlab.uni-regensburg.de/epruefung/ilias-upgrade.git
cd ilias-upgrade/
```

Next, you can use the provided `docker-compose.yml` to instantiate an ILIAS instance using the following command (we're
using ILIAS 7 in this example, feel free to substitute `ILIAS_IMAGE` for other values):

```sh
ILIAS_IMAGE=container.gitlab.uni-regensburg.de/epruefung/sheriff:ilias7 docker compose up -d
```

Now, you should be able to access a blank web server on port `8080`.

By default, the folder mappings are set:

- `ilias-upgrade/data/tmp` maps to `/mnt/tmp` on both containers (MariaDB and ILIAS). This is useful for transferring
  data into the containers.
- `ilias-upgrade/data/mariadb` maps to `/var/lib/mysql` for the MariaDB container. This is where MariaDB stores its data.
- `ilias-upgrade/data/ilias` maps to `/var/www` for the ILIAS container. This is where all ILIAS data is stored.
- Contents of the `conf` folder are mapped to their respective containers at the correct location.
- MariaDB has a blank `root` password.

Furthermore, the `DEVELOPMENT` environment variable is set to `"1"` on the ILIAS container. This is intentional, as the
images are built in a way where they automatically attempt to install/upgrade ILIAS. This behaviour is undesirable for
upgrade procedure, as it can lead to potential data loss.

# Running an upgrade
The following chapter describes a possible strategy to perform upgrades using the contents of this repository.
Before proceeding, make sure that all plugins in your ILIAS installation are disabled, as they will not be updated and
can therefore lead to errors down the line.

## Initializing
First, gather the data you wish to upgrade. Notably, that is your ILIAS directory (e.g. `/var/www/html`, named
`ILIAS-HTML` in code snippets from hereon), your ILIAS data directory (e.g. `/var/www/data`, named `ILIAS-DATA` in code
snippets from hereon) and the contents of your ILIAS MariaDB/MySQL database.

This data now needs to be copied into the Docker containers created by this repository. The following commands may be of
use here:

```sh
# Create a MariaDB dump (in a location readable by the MariaDB container)
sudo mariadb-dump --system=all -u USERNAME -p DATABASE > ilias-upgrade/data/tmp/ilias.sql

# Copy your ILIAS data (in a location readable by the ILIAS container)
sudo cp -r ILIAS-HTML ilias-upgrade/data/ilias/html
sudo cp -r ILIAS-DATA ilias-upgrade/data/ilias/data
```

Make sure to substitute `USERNAME` and `DATABASE` for the username of the ILIAS user in MariaDB and the name of the
ILIAS database respectively.

> :warning: The MariaDB dump created by this dump also includes commands to create necessary users (including root). This
will cause any subsequent SQL statement to fail, as the root user is (usually) already present. Therefore, make sure to
delete all SQL statements that create/grant privileges to the root user before proceeding.

Next, update `ilias-upgrade/data/ilias/html/ilias.ini.php` and `ilias-upgrade/data/ilias/html/data/ilias/client.ini.php`:

- `ilias.ini.php` contains parameters about the domain name of your system, as well as numerous path locations,
    which need to be updated to reflect this new Docker-based environment. Here, make sure to set the URL of your ILIAS
    instance to `http://localhost:8080`.
-   `client.ini.php` needs to be updated, as it contains the connection parameters for MariaDB. Here, make sure to
    update your database hostname to `mariadb`.

Once that's done, you can start up the containers you just created and import your MariaDB dump:

```sh
# Start the containers
ILIAS_IMAGE=container.gitlab.uni-regensburg.de/epruefung/sheriff:ilias7 docker compose up -d

# Import your MariaDB dump
docker compose exec -it mariadb bash
mariadb -D DATABASE < /mnt/tmp/ilias.sql
exit
```

Make sure to replace `DATABASE` with the name of your ILIAS database when running these commands.

Now, when visiting `http://localhost:8080`, you should see your old ILIAS installation. Congrats, that's half the job done!

## Upgrading
With your data fully imported into the docker containers, you can continue on with the actual upgrade. All ILIAS images
provided store the source code of the respective ILIAS version at `/app`. This also includes `/app/entrypoint.sh`,
which details what steps need to be taken. For most upgrades, the steps are as follows:

```sh
docker compose exec -it ilias bash

# Move important data out of the way first, then delete everything in the ILIAS directory
mv /var/www/html/ilias.ini.php /var/www/html/data /mnt/tmp
rm -rf /var/www/html/*

# Copy in the new ILIAS version (and the important data from earlier)
cp -r /app/* /var/www/html/
mv /mnt/tmp/ilias.ini.php /mnt/tmp/data /var/www/html/

# Run the actual upgrade
cd /var/www/html/
php cli/setup.php update

# Check for migration steps
php cli/setup.php migrate
php cli/setup.php migrate   # --run <step> --steps <n-step>
```

> :warning: The steps as described have changed with ILIAS 10. Do not use these steps for ILIAS 10 or above. Refer to
> `/app/entrypoint.sh` in the ILIAS container instead.

Once that's done, you should have an upgraded ILIAS waiting for you at `http://localhost:8080`.
If you want to upgrade further (e.g. from ILIAS 7 to ILIAS 9 via ILIAS 8), simply run the following steps, then repeat
the commands above:

```sh
# Exit the ILIAS container, if you haven't already
exit

# Shut everything down
docker compose down

# Restart with a new ILIAS version
ILIAS_IMAGE=container.gitlab.uni-regensburg.de/epruefung/sheriff:ilias8 docker compose up
```

Once you're at your desired version, you're basically almost done!

## Exporting
Finally, you'll want to export the data from the ILIAS containers into your old infrastructure. To do this, the
following commands may be of help:

```sh
# Start up the containers (if not running already)
ILIAS_IMAGE=container.gitlab.uni-regensburg.de/epruefung/sheriff:ilias8 docker compose up

# Get a new ILIAS dump
docker compose exec -it mariadb bash
mariadb-dump --system=all -u USERNAME -p DATABASE > /mnt/tmp/ilias-new.sql
exit

# Import the new ILIAS dump (you might need to drop the old database first!)
mariadb -u USERNAME -p DATABASE < ilias-upgrade/data/tmp/ilias-new.sql

# (Re-)move your old directories and move in the new data
rm -rf ILIAS-DATA ILIAS-HTML 
mv ilias-upgrade/data/ilias/data ILIAS-DATA
mv ilias-upgrade/data/ilias/html ILIAS-HTML 
```

You might need to also update your operating system afterwards, as some ILIAS versions require newer PHP versions.
Lastly, don't forget to change back the values of `ILIAS-HTML/ilias.ini.php` and
`ILIAS-HTML/data/ilias/client.ini.php` to your previous values!

With all of that done, the upgrade of your ILIAS instance is complete!


# Troubleshooting
When first using this repository to update from ILIAS 5 to ILIAS 11, we ran across some issues, the solutions of which
might also be of relevance to you.

## Duplicate primary key when upgrading from ILIAS 9 to ILIAS 10
With ILIAS 10, the `tst_addtime` table was massively overhauled. Instead of storing the id of the `tst_active` entry
(`tst_addtime.active_fi`), it now stores the user id (`tst_addtime.user_fi`) and test id (`tst_addtime.test_fi`)
directly. These values are retrieved by fetching them from `tst_active`. However, if this fails, the updater instead
simply inserts `0` for the values that it could not find.

When then trying to set both `user_fi` and `test_fi` as foreign keys, this can lead to collisions.

If you run into this issue, simply enter the mariadb container (substituting `DATABASE` for the name of your ILIAS database):

```sh
docker compose exec -it mariadb mariadb -D DATABASE
```

Then, run the following queries:

```sql
-- examine the extent of the damage using these two commands:
SELECT COUNT(*) FROM tst_addtime;
SELECT COUNT(*) FROM tst_addtime WHERE user_fi = '0' OR test_fi = '0';

-- if acceptable, delete the offending entries
DELETE FROM tst_addtime WHERE user_fi = '0' OR test_fi = '0';
```

While this does (irreversably) delete data, we found that this issue affected 29 out of 1355 entries, with these entries
being over 6 months old.

