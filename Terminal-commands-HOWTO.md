### Generic commands

How to view logs?

    less /var/log/nginx/error.log
    less /var/log/nginx/access.log
    less /var/log/postgresql/postgresql-9.4-main.log

In older installations services run under `upstart` with logs found as follows:

    less /var/log/upstart/regularroutes-api.log
    less /var/log/upstart/regularroutes-site.log
    less /var/log/upstart/regularroutes-scheduler.log

In newer installations services have migrated to `systemd`. Logs are mixed in `/var/log/syslog`, but can be separated with `journalctl`:

    journalctl --unit regularroutes-api
    journalctl --unit regularroutes-site
    journalctl --unit regularroutes-scheduler

### Database related

How to run an interactive psql client?

    psql -h 127.0.0.1 -U regularroutes -W -d regularroutes

What is the DB password?
* originally generated during server (devops) setup
* should be found in the regularroutes-xxxx.json files on the server
* [TrafficSense project participants: a copy of the regularroutes.json-file is also on the project drive]

How to set the timezone for the user?

    ALTER USER regularroutes SET timezone='Europe/Helsinki' ;

(Note: Takes effect at the next login to the psql system. 'SET timezone...' is immediate, but not persistent.)

How to check table schema?

    \d device_data

How to list all tables in the current database? 

    \dt

How to insert test data into the device_data table?

    INSERT INTO device_data (device_id, coordinate, accuracy, time, waypoint_id) VALUES (1, ST_Point(60.15498, 24.750289), 42.375, '2014-11-19 10:39:55.239000', 247486601550);

How to copy data from device_data table into a test table?

    CREATE TABLE test (LIKE device_data);
    INSERT INTO test SELECT * FROM device_data WHERE device_id > 75;

How to dump the test table, move it to the development server, and restore it into a corresponding test table?

    pg_dump -h 127.0.0.1 -U regularroutes -W -d regularroutes -F t -t test > test-<date>.tar
    scp test-<date>.tar <user>@address.of.server:.
    pg_restore -h 127.0.0.1 -U regularroutes -W -d regularroutes -F t -t test test-<date>.tar

> Note1: Tables that will be restored may need to be dropped first (in the dependency order: independent first) and then the tables need to be restored in the opposite order (e.g., users, devices, and device_data).

> Note2: The restore-command above may not restore indexes and sequences to the table. Please check and if necessary, add the missing structures with the script from [sql_admin](https://github.com/aalto-trafficsense/regular-routes-server/tree/master/sql_admin). Please check the alternative restoration method below.

Check for gaps in the captured mass transit data:

    SELECT * FROM (SELECT time, LEAD(time) OVER (ORDER BY time), LEAD(time) OVER (ORDER BY time) - time dt FROM mass_transit_data) t0 WHERE dt > INTERVAL '1min';

Dump a batch of mass transit data directly into a compressed file:

    $ psql -h localhost -U regularroutes -d regularroutes -c "COPY (SELECT * FROM mass_transit_data WHERE time >= '2017-04-01' AND time < '2017-05-01') TO stdout" | cut -f2- | bzip2 > mass_transit_data_2017-04.bz2

How to copy test data back to the device_data table?

    INSERT INTO device_data SELECT * FROM test

How to set up a blank database?

Follow the instructions in [sql_admin](https://github.com/aalto-trafficsense/regular-routes-server/tree/master/sql_admin).

How to restore backups into a blank database (without chef)?

    psql> CREATE ROLE regularroutes WITH LOGIN PASSWORD 'qwerty';
    psql> CREATE EXTENSION postgis;
    psql> CREATE TYPE activity_type_enum AS ENUM ('IN_VEHICLE', 'ON_BICYCLE', 'ON_FOOT', 'RUNNING', 'STILL', 'TILTING', 'UNKNOWN', 'WALKING');
    $ pg_restore -d postgres test-<date>.tar

How to run an sql script from psql?

    \i file.sql

How to show the contents of an enum type? 

    \dT+ activity_type_enum

Delete mass transit data older than 7 days:

    delete from mass_transit_data where time < now() - interval '7 days' ;

Reclaim unused space (needs to be done after delete to get some space):

    vacuum ;

### Virtualenv

How to activate virtual environment (in this case named virtualenv)?

    cd /opt/regularroutes
    sudo source virtualenv/bin/activate

> The name of the current virtual environment will now appear on the left of the prompt (e.g. (venv)Your-Computer:your_project UserName$) to let you know that it’s active. From now on, any package that you install using pip will be placed in the venv folder, isolated from the global Python installation.

How to deactivate virtual environment?

    deactivate

How to delete a virtual environment?

    rm -rf virtualenv