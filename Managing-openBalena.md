This document provides common commands for administering openBalena.

Please follow [this](https://www.balena.io/docs/reference/balena-cli/#table-of-contents) official documentation for an exhaustive list of commands

## Common Commands

1. Logging in (Three ways `balena login`, `balena login --credentials` or the following complete command)   

        balena login --credentials --email johndoe@gmail.com --password secret

2. Create a fleet (also known as app in the old versions)

         balena fleet create <fleet-name> (in this documentation we call our fleet MiraPod)

3. To view the list of fleets/details of a particular fleet

         balena fleets / balena fleet MiraPod

4. To view the list of devices/details of a particular device

         balena devices / balena device <device ID>

5. Building and deploying multi-container projects

In the MIRA projects, we have a number of work packages that require different Internet measurement tools. As such, it makes more sense to deploy multiple containers. Currently, the `docker-compose.yml` file contains two applications: Murakami and Ripe-Atlas software probe:

To build these containers, download the `docker-compose.yml` file. `cd` to the directory you saved it the run the following command

         balena deploy --build <fleet-name>