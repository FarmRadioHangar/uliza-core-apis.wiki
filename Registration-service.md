## Test framework

### Prerequisites

#### Docker

### Preparing the test environment

https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/services/tests/registration-middleware/utils/containers.sh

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

### Running the tests
