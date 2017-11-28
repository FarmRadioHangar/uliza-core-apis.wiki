This document describes the steps involved to set up a Docker-based test environment for the registration service; as well as two sets of tests; 

* **[Automated](https://github.com/FarmRadioHangar/uliza-core-apis/wiki/Testing-the-registration-service#running_man-running-the-automated-tests)**: Integration tests using the [Mocha](https://mochajs.org/) test framework, and 
* **[Interactive](https://github.com/FarmRadioHangar/uliza-core-apis/wiki/Testing-the-registration-service#telephone_receiver-interactive-tests)**: These are "live" tests using actual calls, requiring user participation.

### Prerequisites

We'll need Docker, and (at least) [curl](https://curl.haxx.se/), [git](https://git-scm.com/) and the [mysqladmin](https://dev.mysql.com/doc/refman/en/mysqladmin.html) command line tool. A full MySQL server installation is *not* required.

On Ubuntu and other Debian-like systems:

```
sudo apt-get update
sudo apt-get install curl git mysql-client
```

#### Docker

Install [Docker](https://www.docker.com/community-edition). Instructions for Ubuntu 16.04 can be found [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04). Verify that the `docker` daemon is running. 

```bash
sudo systemctl status docker
```
![](https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/docker_running.png)

:warning: **Note:** As described in the Digital Ocean article, add your username to the `docker` group to allow the command to be invoked without having to use `sudo`. This is assumed by the instructions on this page.

```bash
sudo usermod -aG docker ${USER}
su - ${USER}
```

### Clone this repository

```bash
git clone https://github.com/FarmRadioHangar/uliza-core-apis
```

Make a note of the install location. In the remainder of this page, we will refer to this as the *project base directory*. E.g., if you ran `git clone` in `/home/laserpants/`, the base directory is going to be `/home/laserpants/uliza-core-apis`.

### :wrench: Building test images

From the project base directory, run the following commands 

```
docker build services/registration-middleware -t farmradio/registration_service
docker build services/tests/voto-mock-api -t farmradio/voto_mock_api
```

> Building the images will take some time. :coffee: Please be patient. 

### Setting up test environment

To create the Docker containers, either 

* follow the steps outlined in [Preparing the test environment](https://github.com/FarmRadioHangar/uliza-core-apis/wiki/Preparing-the-test-environment),
* or, after verifying [the script's contents](https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/services/tests/registration-middleware/utils/containers.sh), simply run the below command:

> Don't forget to replace {PROJECT_BASE_DIRECTORY} with the location to which you cloned the repository. 

```bash
cd {PROJECT_BASE_DIRECTORY}/services/tests/registration-middleware/
source <(curl -s https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/services/tests/registration-middleware/utils/containers.sh)
```

When prompted, confirm overwriting the `.env` file with the new port assignments.

Next review the output of this command:

```bash
docker ps \
  --format="table {{.Image}}\t{{.Names}}\t{{.Ports}}" \
  --filter="name=ulizatests_*"
```

It should be a list of four running containers. 

```
IMAGE                            NAMES                   PORTS
farmradio/registration_service   ulizatests_middleware   0.0.0.0:32771->3034/tcp
farmradio/uliza_api              ulizatests_api          0.0.0.0:32770->8000/tcp
farmradio/voto_mock_api          ulizatests_voto         0.0.0.0:32769->8089/tcp
mysql:5.7                        ulizatests_db           0.0.0.0:32768->3306/tcp
```

The following link will generate an url pointing to the API endpoint for the Uliza Participants resource.

```bash
echo -e "http://$(docker ps \
  --filter "name=ulizatests_api" \
  --format "{{.Ports}}" | sed -n 's/\([0-9.:]*\).*/\1/p')/api/v1/participants"
```

It should look something like the following (where `xxxxx` is the port assigned by the host system to the Uliza API service).

```
http://0.0.0.0:xxxxx/api/v1/participants
```

Open this url in a web browser. This should give you the browsable API user interface:

![](https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/browsable_api.png)

### :running_man: Running the automated tests

From within the same directory ({PROJECT_BASE_DIRECTORY}/services/tests/registration-middleware/), run

```bash
npm install
```

to install the NPM package dependencies listed in `package.json`. Then, to run the tests, enter

```bash
npm test
```

### :telephone_receiver: Interactive tests