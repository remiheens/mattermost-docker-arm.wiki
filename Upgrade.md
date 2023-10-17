## Upgrade postgresql from 15 to 16. 

Since docker image v9.0.0, I've upgrade postgres to version 16. 

If you had an already installed version, docker service "db" will stop at the startup, because the schema was initiated by a postgres 15, or older. 

To upgrade to a new version, I've use this process : 

```bash
// start a bash into your db container
$ docker exec -it mattermost-docker-arm_db_1 bash
// dump all data for user mattermost
(docker) $ pg_dumpall -U mattermost > dump.sql
// copy dump file to your pc
$ docker cp mattermost-docker-arm_db_1:/dump.sql ./
// stop the stack
$ docker-compose down
// edit docker compose to upgrade to the desired docker image for db service and use a new folder for data
$ vim docker-compose.yml
	-> image: rheens/mattermost-db:v9.1.0
	-> volumes : ./volumes/db.16/var/lib/postgresql/data:/var/lib/postgresql/data
// create volume folders 
$ mkdir -p ./volumes/db.16/var/lib/postgresql/data
// start the stack
$ docker-compose up -d 
// verify the log to ensure that the stack start well
// You have to wait the db initialization process
$ docker-compose logs -f
// copy dump file to the new db container
$ docker cp dump.sql mattermost-docker-arm_db_1:/dump.sql
                             Successfully copied 63.8MB to mattermost-docker-arm_db_1:/dump.sql
// start a bash into the new db container
$ docker exec -it mattermost-docker-arm_db_1 bash
// import the dump file
(docker) $ psql -U mattermost < /dump.sql
// stop the stack
$ docker-compose down
// start the stack to ensure that mattermost application use the fully loaded db
$ docker-compose up -d
// verify the log
$ docker-compose logs -f
```