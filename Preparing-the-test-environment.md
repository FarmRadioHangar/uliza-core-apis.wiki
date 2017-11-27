This page explains the individual commands in the [containers.sh](https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/services/tests/registration-middleware/utils/containers.sh) script.

#### Discard containers left over from previous tests

To avoid "name already in use" errors in subsequent commands; we first stop and remove any containers with names beginning with `ulizatests_`.

```bash
docker rm --force $(docker ps -aq --filter "name=ulizatests_*") 2> /dev/null
```

#### Create a database container

This command runs the `mysql:5.7` image to set up a fresh MySQL installation for the Uliza API, and create a database named `uliza_core`. The `-p "0:3306"` flag will map the container port to the first available port on the host system. 

> If the `mysql` image doesn't exist locally, the Docker client will automatically fetch the image from Docker Hub.

```bash
docker run \
  -d \
  -e "MYSQL_DATABASE=uliza_core" \
  -e "MYSQL_ROOT_PASSWORD=root" \
  -p "0:3306" \
  --name ulizatests_db \
  mysql:5.7
```

#### Wait for database server to accept connections

> You need to have the `mysqladmin` client installed for this step. On Ubuntu, it is part of the `mysql-client` package. A full MySQL server installation is not required.

This command will wait for the database server to become available to accept connections.

```bash
until mysqladmin ping \
  -uroot \
  -proot \
  -h0.0.0.0 \
  -P$(docker ps \
        --format "{{.Ports}}" \
        --filter "name=ulizatests_db" | sed -n 's/[^:]*:\([0-9]*\).*/\1/p') \
        2> /dev/null ; do echo -n "." ; sleep 3 ; done
```

#### Create a mock VOTO API container

```bash
docker run \
  -d \
  -p "0:8089" \
  --name ulizatests_voto \
  farmradio/voto_mock_api
```

#### Create Uliza API container

Next, we create the Uliza API server and link this container to the `ulizatests_db` container we created earlier.

```bash
docker run \
  -d \
  -e "DEBUG=true" \
  -e "DB_ENGINE=django.db.backends.mysql" \
  -e "DB_NAME=uliza_core" \
  -e "DB_USER=root" \
  -e "DB_PASSWORD=root" \
  -e "DB_SERVICE_HOST=ulizatests_db" \
  -e "DB_SERVICE_PORT=3306" \
  -p "0:8000" \
  --link ulizatests_db \
  --name ulizatests_api \
  farmradio/uliza_api
```

#### Create the registration service container

The last container is the registration service itself. It talks to the Uliza API, as  well as the mock VOTO service API.

```bash
docker run \
  -d \
  -p "0:3034" \
  -e "PORT=3034" \
  -e "LOG_LEVEL=DEBUG" \
  -e "VOTO_API_URL=http://ulizatests_voto:8089/api/v1" \
  -e "ULIZA_API_URL=http://ulizatests_api:8000/api/v1" \
  -e "CALL_SCHEDULE_OFFSET=600" \
  -e "MIN_RESCHEDULE_DELAY=172800" \
  --link ulizatests_api \
  --link ulizatests_voto \
  --name ulizatests_middleware \
  farmradio/registration_service
```

#### Apply database migrations

```bash
docker exec -it ulizatests_api ./django.sh makemigrations
docker exec -it ulizatests_api ./django.sh migrate
```

#### List running containers
```bash
docker ps --format="table {{.Image}}\t{{.Names}}\t{{.Ports}}"
```

The output of this command should be a list of **four** running containers. (The actual host port numbers may be different.)

```
IMAGE                            NAMES                   PORTS
farmradio/registration_service   ulizatests_middleware   0.0.0.0:32771->3034/tcp
farmradio/uliza_api              ulizatests_api          0.0.0.0:32770->8000/tcp
farmradio/voto_mock_api          ulizatests_voto         0.0.0.0:32769->8089/tcp
mysql:5.7                        ulizatests_db           0.0.0.0:32768->3306/tcp
```

#### API url

```
echo -e "http://$(docker ps \
  --filter "name=ulizatests_api" \
  --format "{{.Ports}}" | sed -n 's/\([0-9.:]*\).*/\1/p')/api/v1"
```

This command should output an url of the following format.

```
http://0.0.0.0:xxxxx/api/v1
```
