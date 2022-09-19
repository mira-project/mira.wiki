This page briefly explains preparation of [Murakami](https://github.com/m-lab/murakami) to run on MIRA Pod. The official documentation is found [here](https://github.com/m-lab/murakami/tree/main/docs). Since MIRA project runs on openBalena, we will only document a 'how-to' run Murakami on openBalena.

# Installation and Use - Murakami Containers on One or More openBalena Managed Devices

Murakami supports management of a fleet of Murakami devices using [openBalena](https://balena.io/open). Murakami containers for use with openBalena are
built using the `Dockerfile.template` file in the main directory of [Murakami](https://github.com/m-lab/murakami) repository.

## Supported System Architectures for Balena Managed Murakami Devices

Murakami has been tested using devices of the following architectures on Balena
Platform.

* armv7hf
* aarch64

## Quick Setup for Balena Cloud Managed Murakami Deployment

1. Clone the Murakami repo from GitHub
2. Setup your project on openBalena
3. [Install](https://github.com/balena-io/balena-cli/blob/master/INSTALL.md) the `balena-cli` tool
4. Install BalenaOS for each project device
5. Configure fleet-wide and device-specific variables
6. Push/build release and apply to managed devices

## Setup your project on openBalena

There are different ways setup murakami on openBalena:
* Building your own image
* Using Docker images from DockerHub by M-Lab

In this guide, we built our image using [this](https://github.com/m-lab/murakami/blob/main/docs/BUILD.md#building-murakami-container-images) guide and then used the image as defined in the docker-compose file in this repository. 
However, if you prefer building your on images, follow this guide.
Deployment of applications to openBalena has already been covered here. 
We will now focus on configuring Murakami on openBalena.

## Configuring Fleet-Wide and Device-Specific Variables

To use Murakami on a Balena managed device, first clone the code
repository to your local machine. The file `Dockerfile.template` will be used to
build the container image on openBalena's build servers, and deploy it to your
project devices. This guide will assume you have setup a project on Balena
Platform.

We recommend configuring Murakami on Balena managed devices using variables
defined in your openBalena project, rather than in a local text or `.toml`
configuration file containing your variables.

We have some settings that apply to all devices in the
openBalena fleet, and others that apply to each individual device.

### Step 1: We set the following fleet-wide variables:

```
NAME                             VALUE
MURAKAMI_EXPORTERS_GCS_TYPE      gcs
MURAKAMI_EXPORTERS_LOCAL_ENABLED 1
MURAKAMI_EXPORTERS_LOCAL_PATH    /data/
MURAKAMI_EXPORTERS_LOCAL_TYPE    local
MURAKAMI_EXPORTERS_GCS_ACCOUNT   your-gcp-service-account@your-gcp-project.iam.gserviceaccount.com
MURAKAMI_EXPORTERS_GCS_ENABLED   1
MURAKAMI_EXPORTERS_GCS_KEY       /murakami/configs/your-service-account-keyfile.json
MURAKAMI_EXPORTERS_GCS_TARGET    gs://your-gcs-bucket/
MURAKAMI_EXPORTERS_SCP_TYPE      scp
MURAKAMI_EXPORTERS_SCP_ENABLED   1
MURAKAMI_EXPORTERS_SCP_KEY       /murakami/configs/ssh-private-key-filename
MURAKAMI_EXPORTERS_SCP_PORT      22
MURAKAMI_EXPORTERS_SCP_TARGET    our-scp-server-hostname-or-IP-address:murakami-exported-data/
MURAKAMI_EXPORTERS_SCP_USERNAME  your-scp-username
```
Where MURAKAMI_EXPORTERS_GCS_TYPE takes three values, 
* `gsc` if you plan to push the results to Google Cloud Services
* `local` if you plan to store the results on the openBalena device (in this case MIRA Pod)
* `scp` if you plan to send the results to one of your central servers or your local computer.

You can enable all these storage options by toggling them to 1 or you may choose your desired storage type.
For example, to enable gcs, set MURAKAMI_EXPORTERS_GCS_ENABLED to  1.
All these environment variables can be added to your openBalena project using command

        balena env add <variable> <value> --<fleet-name>
For example, to enable gcs type the following command on CLI:

        balena env add MURAKAMI_EXPORTERS_GCS_ENABLED 1 --MiraPod

### Step 2: And these values, specific to an individual Murakami device:

```
MURAKAMI_SETTINGS_WEBTHINGS       0
MURAKAMI_SETTINGS_PORT            80
MURAKAMI_SETTINGS_LOGLEVEL        INFO
MURAKAMI_SETTINGS_IMMEDIATE       1
MURAKAMI_SETTINGS_LOCATION        mydevicelocation
MURAKAMI_SETTINGS_NETWORK_TYPE    home
MURAKAMI_SETTINGS_CONNECTION_TYPE wired
```

In this example, we can define the same exporters for all Balena managed devices
using fleet level variables, so that all data goes to one or more centralized
locations. And using the second set of variables applied to the individual
device lets us customize the variables used in naming output files:
LOCATION, CONNECTION_TYPE, and NETWORK_TYPE.

## Push/Build Balena Cloud Project Release

Pushing a release to your Balena Cloud fleet is straightforward. If you're
using SCP and/or GCS exporters, as with the [Standalone Murakami](https://github.com/m-lab/murakami/blob/master/docs/INSTALL-MURAKAMI-STANDALONE.md) device, when using SCP and GCS exporters, the relevant key files need to be accessible in the container. 

Add your GCS service account keyfile and/or your SCP private key to the folder: `configs/`

Then kick off a container build for your Balena Cloud project:
`balena push your-balena-fleet-name -c`

The `-c` flag tells Balena to not use previously cached container layers.

## Configuring Murakami

Follow [this](https://github.com/m-lab/murakami/blob/main/docs/CONFIGURING-MURAKAMI.md) guide to configure Murakami tests

For example, to enable NDT7 test using Balena fleet/device variables, run:

      balena env add MURAKAMI_TESTS_NDT7_ENABLED 1 --fleet MiraPod

## Updating Murakami

For Balena Cloud fleet deployments, update your Murakami installations by:
* Pulling recent changes from `m-lab/murakami` master branch into your local
  copy, fork, or merge upstream changes into your fork/branch.
* Ensure your configuration files, key files, and/or service account files are
  present in your local system
* Push a new release to your Balena Cloud fleet