This document describes, in depth, the steps required to set up and manage a Docker-based environment for testing the [Uliza registration service middleware](https://github.com/FarmRadioHangar/uliza-core-apis/wiki/Registration-process-overview), based on two different test strategies:

* **[Automated](https://github.com/FarmRadioHangar/uliza-core-apis/wiki/Testing-the-registration-service#running_man-running-the-automated-tests)**: Integration tests using the [Mocha](https://mochajs.org/) test framework (Node.js), and 
* **[Interactive](https://github.com/FarmRadioHangar/uliza-core-apis/wiki/Testing-the-registration-service#telephone_receiver-interactive-tests)**: These are "live" tests involving actual calls and user participation.

The steps detailed in this document assume a GNU/Linux or Unix-like environment, and have been successfully completed on Ubuntu 16.04. Results on other systems may vary.

### Prerequisites

We'll need [Docker](https://www.docker.com/community-edition), [Node](https://nodejs.org), [npm](https://www.npmjs.com/get-npm), and (at least) [curl](https://curl.haxx.se/), [git](https://git-scm.com/) and the [mysqladmin](https://dev.mysql.com/doc/refman/en/mysqladmin.html) command line tool. A full MySQL server installation is *not* required. **A reliable and reasonably fast Internet connection is strongly recommended for building the Docker images.**

On Ubuntu and other Debian-like systems:

```
sudo apt-get install curl git mysql-client
```

#### Docker

Install [Docker](https://www.docker.com/community-edition). Instructions for Ubuntu 16.04 can be found [here](https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-16-04). Verify that the `docker` daemon is running. E.g.,

```bash
sudo systemctl status docker
```
![Docker daemon is running](https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/docs/assets/docker_running.png)

:warning: **Note:** As described in the Digital Ocean article, make sure to add your username to the `docker` group, allowing for the command to be invoked without having to use `sudo`. This is assumed in the instructions given below.

```bash
sudo usermod -aG docker ${USER}
su - ${USER}
```

#### Node and npm

Install [Node.js](https://nodejs.org) and the [npm](https://www.npmjs.com/get-npm) tool. Instructions for Ubuntu 16.04 can be found [here](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04). Run the command `node --version && npm --version` to verify the installation.

### Clone this repository

```bash
git clone https://github.com/FarmRadioHangar/uliza-core-apis
```

Make a note of the location of the cloned repo. In the remainder of this page, we will refer to this as the *project base directory*. E.g., if you ran `git clone` in `/home/laserpants/`, the base directory is going to be `/home/laserpants/uliza-core-apis`.

### :wrench: Building the test images

**Note:** A great deal of network traffic is involved in this step. 

In addition to the MySQL database, which is readily available from Docker Hub, three custom images are required:

|    | Description                                  | Repository |                                |
|----|----------------------------------------------|------------|--------------------------------|
| 1. | Registration middleware                      | farmradio/registration_service | [Dockerfile](https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/services/registration-middleware/Dockerfile) |
| 2. | Mock VOTO API (used in the automated tests)  | farmradio/voto_mock_api        | [Dockerfile](https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/services/tests/voto-mock-api/Dockerfile) |
| 3. | Uliza API server                             | farmradio/uliza_api            | [Dockerfile](https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/django-api/Dockerfile) |

> Replace {PROJECT_BASE_DIRECTORY} with the location to which you cloned the repository. 

To build these, move to the project base directory, i.e., `cd {PROJECT_BASE_DIRECTORY}/` and then run the following commands:

```
docker build services/registration-middleware -t farmradio/registration_service
docker build services/tests/voto-mock-api -t farmradio/voto_mock_api
docker build django-api -t farmradio/uliza_api
```

Building the images will take some time. :coffee: Please be patient. 

### Test environment orchestration 

Now that we have the necessary images, make sure you are in `services/tests/registration-middleware/`, relative to the project base directory.

> Replace {PROJECT_BASE_DIRECTORY} with the location to which you cloned the repository. 

```bash
cd {PROJECT_BASE_DIRECTORY}/services/tests/registration-middleware/
```

Then, to create the Docker containers, verify [the script's contents](https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/services/tests/registration-middleware/utils/containers.sh), and **run the below command**:

```bash
source <(curl -s https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/services/tests/registration-middleware/utils/containers.sh)
```

> If you are having trouble running this script, or want to change its behavior, have a look at [Preparing the test environment](https://github.com/FarmRadioHangar/uliza-core-apis/wiki/Preparing-the-test-environment).

When prompted, confirm overwriting the `.env` file with the new port assignments. Inspect the contents of this file using the command `cat .env`. :cat2: 

*Example output:*

```
REG_SERVICE_URL=http://0.0.0.0:32779
DB_HOST=0.0.0.0
DB_PORT=32776
ULIZA_API_URL=http://0.0.0.0:32778/api/v1
VOTO_API_URL=http://0.0.0.0:32777/api/v1
VOTO_API_KEY=XXX_TEST_KEY_XXX
```

| Known issue |
|------|
| The Django migrations seem to fail sometimes with an error: `Unable to create the django_migrations table ((1050, "Table 'django_migrations' already exists"))`, which results in some tables missing. Right now I am not sure why this happens, but as a workaround, simply run the script again. |

Next, review the output of this command:

```bash
docker ps \
  --format="table {{.Image}}\t{{.Names}}\t{{.Ports}}" \
  --filter="name=ulizatests*"
```

It should be a list of four running containers. 

*Example output:*

```
IMAGE                            NAMES                   PORTS
farmradio/registration_service   ulizatestsmiddleware   0.0.0.0:32771->3034/tcp
farmradio/uliza_api              ulizatestsapi          0.0.0.0:32770->8000/tcp
farmradio/voto_mock_api          ulizatestsvoto         0.0.0.0:32769->8089/tcp
mysql:5.7                        ulizatestsdb           0.0.0.0:32768->3306/tcp
```

#### Browsable API

The following command will generate an url pointing to the API endpoint for the Uliza Participants resource.

```bash
echo -e "http://$(docker ps \
  --filter "name=ulizatestsapi" \
  --format "{{.Ports}}" | sed -n 's/\([0-9.:]*\).*/\1/p')/api/v1/participants/"
```

It should look something like the following (where `xxxxx` is the port assigned by the host system to the Uliza API server).

```
http://0.0.0.0:xxxxx/api/v1/participants/
```

Open this url in a web browser. This should give you the browsable API user interface:

![Django browsable API](https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/docs/assets/browsable_api.png)

### :running_man: Running the automated tests

From within the same directory (i.e., {PROJECT_BASE_DIRECTORY}/services/tests/registration-middleware/), run

```bash
npm install
```

to install the npm package dependencies listed in `package.json`. Then, to run the tests, enter

```bash
npm test
```

![Mocha tests](https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/docs/assets/mocha.png)

No actual calls are scheduled during these tests. Once verified that the automated tests pass without errors, we can proceed to test the system using real calls by pointing the registration service to the VOTO API.

#### Errors

* Use the [issue tracker](https://github.com/FarmRadioHangar/uliza-core-apis/issues) to report any errors. 
* Make sure all errors are resolved before proceeding to the interactive tests.

### :telephone_receiver: Interactive tests

For the live tests, we will run the `containers.sh` script again, this time passing a `live` parameter, which instructs the script to point the registration middleware to VOTO's API instead of the mock API server (used by the Mocha tests). Again, check [the script's contents](https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/services/tests/registration-middleware/utils/containers.sh) and run the following command:

```bash
read -p "Enter your VOTO API key: " VOTO_KEY && \
  source <(curl -s https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/services/tests/registration-middleware/utils/containers.sh) \
  live \
  "$VOTO_KEY"
```

| Known issue |
|------|
| The Django migrations seem to fail sometimes with an error: `Unable to create the django_migrations table ((1050, "Table 'django_migrations' already exists"))`, which results in some tables missing. Right now I am not sure why this happens, but as a workaround, simply run the script again. |

Running,

```bash
docker ps \
  --format="table {{.Image}}\t{{.Names}}\t{{.Ports}}" \
  --filter="name=ulizatests*"
```

we should now have three running containers:

```
IMAGE                            NAMES                  PORTS
farmradio/registration_service   ulizatestsmiddleware   0.0.0.0:32785->3034/tcp
farmradio/uliza_api              ulizatestsapi          0.0.0.0:32784->8000/tcp
mysql:5.7                        ulizatestsdb           0.0.0.0:32783->3306/tcp
```

#### Ngrok

From a new terminal window, run

```bash
docker exec -it ulizatestsmiddleware ./ngrok http 3034
```

This will open up a tunnel to port 3034 on localhost, inside the registration service container. This is to enable the server to receive webhook notifications from within the dockerized environment. Make sure you leave the ngrok session running throughout the tests.

![Ngrok](https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/docs/assets/ngrok.gif)

We need to create a test survey in VOTO, and associate this survey with a registration tree. For this example we will use a tree with id 1145. To create the webhook url, append `/responses?tree_id=<tree_id>` to the ngrok tunnel url (indicated by a red rectangle in the screenshot), where `<tree_id>` is the id of the selected tree. 

When creating the survey in VOTO, under "Advanced Options"; 

* Create an url in the format `http://<tunnel>.ngrok.io/responses?tree_id=<tree_id>`, where `<tunnel>` is the subdomain of your ngrok tunnel and `<tree_id>` is the id of the selected VOTO tree;
* Enter this url in the webhook "Destination" field; and 
* Select **POST** in the "Method" drop-down.

<!--

#### Survey-tree association

Next, we need to associate the survey with a registration tree. This "link" is established through the `/voto_survey_registration_tree` Uliza API endpoint. See the [Registration process overview](https://github.com/FarmRadioHangar/uliza-core-apis/wiki/Registration-process-overview) wiki page or the API documentation for details. 

> **Uliza API documentation:** API documentation can be accessed by appending `/api/docs/` to the url of the Uliza API server; e.g., ht<span>tp://</span>dev.uliza.fm/api/docs/.

For example, the following request associates survey 808 with tree 42. 

```bash
curl -XPOST -H 'Content-Type: application/json' \
  -d '{"voto_survey_id": 808, "voto_tree_id": 42}' \
  http://0.0.0.0:xxxxx/api/v1/voto_survey_registration_tree/
```

After creating a tree in VOTO, use the following script, which will prompt you for the survey and tree ids, and subsequently POST the information to the Uliza API. 

```bash
read -p 'VOTO Survey ID: ' SURVEY_ID && \
read -p 'VOTO Tree ID: ' TREE_ID && \
curl \
  -XPOST \
  -H 'Content-Type: application/json' \
  -d "{\"voto_survey_id\":$SURVEY_ID,\"voto_tree_id\":$TREE_ID}" \
  http://$(docker ps --filter "name=ulizatestsapi" --format "{{.Ports}}" \
  | sed -n 's/\([0-9.:]*\).*/\1/p')/api/v1/voto_survey_registration_tree/ 
```

> **Note:** At most one registration tree can be associated with any given survey. That is, the relation constitutes a [partial function](https://en.wikipedia.org/wiki/Partial_function) between surveys and trees. Therefore, if you want to associate a tree with a survey which is already linked to another tree, you must use **PUT** or **PATCH** instead of **POST**.

-->

#### Tailing log output

For debugging purposes, it is useful to tail the log output of the different containers. To do so &ndash; in separate terminal windows &ndash; run the following two commands:

```bash
docker logs --follow ulizatestsapi
```

```bash
docker logs --follow ulizatestsmiddleware
```

(screenshot)

```bash
read -p 'VOTO API key: ' VOTO_API_KEY && \
read -p 'Survey ID: ' SURVEY_ID && \
read -p 'Test phone number: ' PHONE_NUMBER && \
curl \
  -X POST \
  -F "api_key=$VOTO_API_KEY" \
  -F "survey_id=$SURVEY_ID" \
  -F "send_to_phones=$PHONE_NUMBER" \
  https://go.votomobile.org/api/v1/outgoing_calls
```

> **Tip:** Instead of specifying the webhook url from the VOTO web admin interface, these values can also be given as parameters in the request to schedule the survey. In this case, add two field-value pairs to the previous command; `webhook_url` and `webhook_method`:

```bash
read -p 'Ngrok tunnel subdomain: ' NGROK_SUBDOMAIN && \
curl \
  -X POST \
  ...
  -F "webhook_url=http://$NGROK_SUBDOMAIN.ngrok.io/responses" \
  -F 'webhook_method=POST' \
  https://go.votomobile.org/api/v1/outgoing_calls
```

#### Faking webhooks

Another useful interactive test strategy is to send "fake" webhooks directly to the registration service. The following command emulates the webhook request generated by a survey response.

```bash
read -p 'Survey ID: ' SURVEY_ID && \
read -p 'Test phone number: ' PHONE_NUMBER && \
curl \
  -X POST \
  -H 'Content-Type: application/x-www-form-urlencoded' \
  -d "\
question_id=127375&\
survey_id=$SURVEY_ID&\
response_type=1&\
content_type=1&\
subscriber_phone=$PHONE_NUMBER" \
  http://$(docker ps \
    --filter "name=ulizatestsmiddleware" \
    --format "{{.Ports}}" | sed -n 's/\([0-9.:]*\).*/\1/p')/responses
```