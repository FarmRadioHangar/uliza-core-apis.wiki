#### Create database container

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

```bash
echo "Waiting for mysql to accept connections"
until mysqladmin ping \
  -uroot \
  -proot \
  -h0.0.0.0 \
  -P$(docker ps \
        --format "{{.Ports}}" \
        --filter "name=ulizatests_db" | sed -n 's/[^:]*:\([0-9]*\).*/\1/p') \
        2> /dev/null ; do echo -n "." ; sleep 3 ; done
```

#### Mock VOTO API container

```bash
docker run \
  -d \
  -p "0:8089" \
  --name ulizatests_voto \
  farmradio/voto_mock_api
```

#### Create Uliza API container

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

#### Registration service container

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
docker ps
```



