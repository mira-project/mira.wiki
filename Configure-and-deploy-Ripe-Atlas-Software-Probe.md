This is a how-to for Ripe-Atlas Software Probe. To run a software probe on MIRA Pod, we follow two steps:

1. [Build](https://github.com/Jamesits/docker-ripe-atlas#building) a Ripe-Atlas probe image  or use the prebuilt image
2. Register the software probe.

## Build a Ripe-Atlas probe image  or use the prebuilt image

In the `docker-compose.yml` file, we have used [this]() prebuilt image described [here](https://github.com/Jamesits/docker-ripe-atlas).

## Register the software probe

* Fetch the generated public key:

         cat /var/atlas-probe/etc/probe_key.pub

* [Register](https://atlas.ripe.net/apply/swprobe/) the probe with your public key. After the registration is manually processed, you'll see your new probe in your account. probe.

