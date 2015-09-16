Q: How to view error and access logs

A:

    less /var/log/nginx/error.log
    less /var/log/nginx/access.log
    less /var/log/postgresql/postgresql-9.4-main.log

Q: How to run interactive psql client?

A:
 
    psql -h 127.0.0.1 -U regularroutes -W -d regularroutes

Q: What is DB password?

A: check regularroutes.json file at Google Drive 

Q: How to check table schema? 

A:
    \d device_data

Q: How to list all tables in the current database? 

A:
    \dt

Q: How to insert test data into device_data table?

A:

    INSERT INTO device_data (device_id, coordinate, accuracy, time, waypoint_id) VALUES (1, ST_Point(60.15498, 24.750289), 42.375, '2014-11-19 10:39:55.239000', 247486601550);