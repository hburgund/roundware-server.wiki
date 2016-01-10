This page is to help figure out the best process for upgrading from the MySQL version of RW to the Postgresql version. The goal is to provide a reasonable upgrade path that migrates the codebase and existing databases to the new Postgresql-based system.

The primary code for this upgrade is in the`speaker-polygon` branch of the `LostItem` fork of Roundware:

```
https://github.com/LostItem/roundware-server/tree/feature/speaker-polygons
```

## Basic Process Overview
1. Dump data to fixture using django `dumpdata` from most recent MySQL-based commit
2. Update to initial Postgres commit (i.e. no schema changes yet) update dependencies and `loaddata` fixture
3. Update to newest Postgres commit and perform data and schema migrations

## Manual Process for Vagrant VM testing

### Preparation
* dump data from current production install
```
sudo su - roundware -c "/var/www/roundware/source/roundware/manage.py dumpdata rw > ~/rw-pre-postgres.json"
```

### Vagrant Steps
* `git checkout develop` c71270b (will create tag for proper commit: `pre-postgres`)
* `vagrant up`
* update server to initial postgres version before any schema changes: `git checkout psql-conversion`
* vagrant ssh
* install dependencies _(should these be incorporated into the code for the tag and run using vagrant provision?)_
```
sudo apt-get install binutils libproj-dev gdal-bin postgresql-server-dev-9.3 postgresql-9.3-postgis-2.1 libgdal-dev
sudo pip install psycopg2 geopy 
```
_(should we include pip requirements updates in this commit so only have to run `pip install -r requirements/common.txt`?)_

* `vagrant provision` _(mainly/exclusively to perform postgres config stuff)_
* import dumped db into postgres db: `python manage.py loaddata rw-pre-postgres.json`
** may need to bump up available memory if fixture is large (required 4G RAM for my ~140M fixture in vagrant)
* update to `feature/speaker-polygons` branch: `git checkout feature/speaker-polygons` _(need to create specific commit tag once code is cleaned up)_
* run pip installs: `pip install -r requirements/common.txt`
* `pip install django==1.7.1` _(not sure why this wasn’t already at django==1.7.1, but migration issue otherwise; better to update common.txt and run above command once?)_
* apply new migrations: `python manage.py migrate`
* `./runserver.sh`

### Not verified yet
* update to commit with data migrations followed by schema clean-up migrations and admin changes: `git checkout postgres-final`
** removing speaker fields: `mindistance` `maxdistance` `latitude` `longitude` from `models.py` and `admin.py`
* run data migrations: `python manage.py migrate`

## Production Server Process

#### Coming soon once we figure out the above...
