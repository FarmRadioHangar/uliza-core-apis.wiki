## Test framework

### Prerequisites

We'll need (at least) [curl](https://curl.haxx.se/), [git](https://git-scm.com/) and the [mysqladmin](https://dev.mysql.com/doc/refman/en/mysqladmin.html) command line tool. **Note:** A full MySQL server installation is *not* required.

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

:warning: **Note:** As described in the Digital Ocean article, add your username to the `docker` group to allow the command to be invoked without having to use `sudo`. This is assumed by the instructions on this page.

```bash
sudo usermod -aG docker ${USER}
su - ${USER}
```

#### Clone this repository

```bash
git clone https://github.com/FarmRadioHangar/uliza-core-apis
```

Make a note of the install location. In the remainder of this page, we will refer to this as the *project base directory*. E.g., if you run `git clone` in `/home/laserpants/`, this directory is going to be `/home/laserpants/uliza-core-apis`.

### Building test images

From the project base directory, run the following commands 

```
docker build services/registration-middleware -t farmradio/registration_service
```

> Building the images will take some time. :coffee: Please be patient. 

### Setting up Dockerized test environment

To create the Docker containers, either 

* follow the steps outlined in [Preparing the test environment](https://github.com/FarmRadioHangar/uliza-core-apis/wiki/Preparing-the-test-environment),
* or, after verifying [its contents](https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/services/tests/registration-middleware/utils/containers.sh), simply run the below command:

```bash
source <(curl -s https://raw.githubusercontent.com/FarmRadioHangar/uliza-core-apis/master/services/tests/registration-middleware/utils/containers.sh)
```

### Running the automated tests

### Live tests