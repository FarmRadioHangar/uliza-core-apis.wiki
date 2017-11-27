## Test framework

### Prerequisites

### Preparing the test environment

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

