# Additional information

This page contains additional information that was gathered from a successful test run of using this project.

## Commands used for upgrading test installation

```sh
sudo lvcreate -s -L 32G -n backup-2026-02-11 /dev/data/mysql
sudo lvcreate -s -L 32G -n backup-2026-02-11-www /dev/data/www
zypper migration

umount /var/lib/mysql  
lvchange -an /dev/data/backup-2026-02-11
lvextend -L +9G /dev/data/mysql
lvchange -ay /dev/data/mysql
mount -a
xfs_growfs /dev/data/mysql
mysql -u ilias_v10 -p ilias_v10 < databasev2.sql
nano client.ini.php 
nano ilias.ini.php
```