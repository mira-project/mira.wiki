This page describes how the MIRA pods are prepared to run [openBalena](https://www.balena.io/open/), an open-source version of balenaCloud. balenaCloud is the IoT fleet management platform for managing the MIRA pods. We start with the [installation documentation](https://www.balena.io/open/docs/getting-started) for openBalena. Thereafter, we will describe the setup of measurement probes to run on openBalena.

**1.Installation of openBalena- Ubuntu 18 or 20**

For detailed and updated information, follow the documentation on the official page [HERE](https://www.balena.io/open/docs/getting-started). Otherwise, we will still provide the installation guide for the MIRA setup.

This guide will walk you through the steps of deploying an openBalena server that, together with the balena CLI, will enable you to create and manage a fleet of devices running on your own infrastructure, on-premises or in the cloud. The openBalena servers must be reachable by the devices, which is easiest to achieve with cloud providers like AWS, Google Cloud, Digital Ocean and others.

This guide assumes a setup with two separate machines:
 * The openBalena server, running Linux. These instructions were tested with an Ubuntu 18.04 x64 server.
 * The local machine running Linux, Windows or macOS where the balena CLI runs (as a client to the openBalena server). The local machine should also have a working installation of [Docker](https://docs.docker.com/get-docker/) so that application images can be built and deployed to your devices. However, it is also possible to use balenaEngine on a balenaOS device instead of Docker.

1.1. Step 1 : Domain Configuration
 * Determine the domain name to be used. Make sure it is resolvable. In this example, we will use miraproject.org as a sample domain.
 * Then create the following CNAME DNS records to point to miraproject.org: 
   - api.miraproject.org
   - s3.miraproject.org
   - registry.miraproject.org
   - vpn.miraproject.org
   - tunnel.miraproject.org

1.2. Step  : Server Preparation
Login to the server via SSH and run the following commands.
* First, install or update essential software:

       apt-get update && apt-get install -y build-essential git docker.io libssl-dev nodejs npm

* Install docker-compose:

      curl -L https://github.com/docker/compose/releases/download/1.27.4/docker-compose-Linux-x86_64 -o /usr/local/bin/docker-compose
      chmod +x /usr/local/bin/docker-compose

* Test your docker-compose installation

      docker-compose --version.

* Create a new user, assign admin permissions and add to docker group:

      adduser balena
      usermod -aG sudo balena
      usermod -aG docker balena

1.3. Install openBalena on the server
* On the server still, login as the new user and change into the home directory:
 
      su balena
      cd ~

* Clone the openBalena repository and change into the new directory:

      git clone https://github.com/balena-io/open-balena.git
      cd open-balena/

* Run the quickstart script as below. This will create a new config directory and generate appropriate SSL certificates and configuration for the server. The provided email and password will be used to automatically create the user account for interacting with the server and will be needed later on for logging in via the balena CLI. Replace the domain name for the -d argument appropriately. Here -c installs and configures Let's Encrypt digital certificate to be used by the services.

      ./scripts/quickstart -U <email@address> -P <password> -d miraproject.org -c

* For more available options, see the script's help:

      ./scripts/quickstart -h

* At this point, the openBalena server can be started with:

      systemctl start docker
      ./scripts/compose up -d

* The -d argument spawns the containers as background services.

* Tail the logs of the containers with:

      ./scripts/compose exec <service-name> journalctl -fn100

* Replace <service-name> with the name of any one of the services defined in compose/services.yml; eg. api or registry.

* The server can be stopped with:

      ./scripts/compose stop

* When updating openBalena to a new version, the steps are:

      ./scripts/compose down
      git pull
      ./scripts/compose build
      ./scripts/compose up -d

1.4. Test the openBalena server

* To confirm that everything is running correctly, try a simple request from the local machine to the server:

       curl -k https://api.mydomain.com/ping
       OK

**Congratulations!** The openBalena server is up and running. The next step is to setup the local machine to use the server, provision a device and deploy a small project.



