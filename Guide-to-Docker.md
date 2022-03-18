### Prerequisites

* Docker and Docker-compose installed (Docker engine on windows installs both docker and docker-compose cli)
* PGAdmin4 GUI to view database data
* Create a db-backups directory in root of the lucky parking branch (master, dev, or citation-analysis) and download the SQL restore script from the google drive into the newly created directory (Lucky Parking Drive / psql-backups / lp-db-dev.sql)
* Create a .env file in the root with the proper credentials and config (ask someone from the team to get this)


### **Setting up Docker**

Docker is the recommended approach to quickly getting started with local development. Docker helps create a local/offline environment of almost anything (source code, database, etc) on your computer.

The recommended installation method for your operating system can be found [here](https://docs.docker.com/install/).

For both Windows and Mac, the Docker Engine installs both the Docker and Docker-compose CLI. For Linux, docker-compose is downloaded separately. Installation for docker-compose for linux can be found [here](https://docs.docker.com/compose/install/).

More on using Docker and the concepts of containerization:

* [Get started with Docker](https://docs.docker.com/get-started/)

#### **Docker installation troubleshooting**

If you are on Windows and get 'You are not allowed to use Docker, you must be in the "docker-users" group' as an error message, the following wiki page is a guide for solving te issue:
- [Windows docker-users group error guide](https://github.com/hackforla/website/wiki/Adding-local-user-accounts-to-the-docker-users-group-on-Windows-10)

Installing WSL2 on windows
- https://docs.microsoft.com/en-us/windows/wsl/install-win10

### Common Docker and Docker-compose commands:

*Note:* For linux users, docker and docker-compose needs to be preceded with `sudo`

1. `docker-compose up --build`

Docker will look for a docker-compose file in the current directory and run it. It will build a new container if it doesn't exist yet.

2. `docker-compose down`

Stop the currently running container based on the docker-compose file in the current directory.

3. `docker-compose down -v`

Same as #2, but any associated volumes will also be deleted. On the next build, the volume will be recreated from scratch.

4. `docker volume ls`

Lists the current volumes created by docker.

5. `docker volume prune`

Prunes any orphaned volume. An orphaned volume is a volume that is not attached to any container.

6. `docker image ls`

Lists the current images downloaded by docker.

7. `docker image prune`

Prunes any orphaned images. Whenever docker-compose builds a new container, it also creates an associated image with it. It is a good idea
to prune these once in a while.

8. `docker container ls`

Lists the current containers created by docker.

9. `docker container prune`

Prunes any orphaned containers.

And more to come...