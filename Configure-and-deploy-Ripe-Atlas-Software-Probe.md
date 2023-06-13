This is a how-to for Ripe-Atlas Software Probe. To run a software probe on MIRA Pod, we follow two steps:

1. [Build](https://github.com/Jamesits/docker-ripe-atlas#building) a Ripe-Atlas probe image  or use the prebuilt image
2. Register the software probe.

## Build a Ripe-Atlas probe image  or use the prebuilt image

In the `docker-compose.yml` file, we have used [this]() prebuilt image described [here](https://github.com/Jamesits/docker-ripe-atlas).

## Register the software probe

* Fetch the generated public key:

         cat /var/lib/balena/volumes/9_key_file/_data/probe_key.pub

You can do this by including this command in the `docker-compose.yml` file so that it runs during build. Alternatively, you can ssh into a device and run this command inside the Pod. Copy the public key to be required by the next step.

* [Register](https://atlas.ripe.net/apply/swprobe/) the probe with your public key. After the registration is manually processed, you'll see your new probe in your account. probe.


## Auto Update

Use this recipe for auto-updating the docker container.

        docker run --detach --restart=always -v /var/run/docker.sock:/var/run/docker.sock --name watchtower containrrr/watchtower --cleanup --label-enable

Then start the RIPE Atlas container with argument `--label=com.centurylinklabs.watchtower.enable=true`.

## Backup

All the config files are stored at /var/atlas-probe. Just backup it.
