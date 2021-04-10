# MIRA Pod
The _MIRA pod_ is a simple Raspberry Pi version 4 device with BalenaOS installed. If you are interested in hosting a MIRA pod, we will send you one and you just need to plug it into your network, preferably over ethernet. The MIRA pod is centrally controlled through the Balena Cloud service, a tool for managing a fleet of Linux-based devices.

### Disclaimer:
**`MIRA Pods carry active measurements only and do not inspect network traffic.`**

Currently, it is hosting two measurement software platforms:
1. [Measurement-Lab Murakami NDT Client](https://github.com/m-lab/murakami)
2. [RIPE Atlas Software probe](https://atlas.ripe.net/docs/software-probe)

## M-Lab Murakami tool
Murakami is a tool for creating an automated internet measurement service, running in a Docker container. A Murakami measurement container will automatically run supported tests four times a day using a randomized schedule and can be configured to export each test result to a local storage device, to one or more remote servers via SCP, or to a Google Cloud Storage bucket. Results are saved as individual files in JSON new line format (.jsonl).

The Murakami runs the following tests:
* [M-Lab Network Diagnostic Tool](https://www.measurementlab.net/tests/ndt/) (NDT)
  * [ndt5-client-go](https://www.github.com/m-lab/ndt5-client-go)
  * [ndt7-client-go](https://www.github.com/m-lab/ndt7-client-go)
* [Neubot DASH](https://github.com/neubot/dash) - Dynamic Adaptive Streaming over HTTP, hosted by M-Lab
* [speedtest-cli](https://github.com/sivel/speedtest-cli) - A community-developed command line test for testing internet bandwidth using speedtest.net (OOKLA).
  * Both multi-stream and single-stream tests are supported

More details [here](https://github.com/m-lab/murakami).

## RIPE Atlas software probe

RIPE Atlas is "a global network of thousands of probes that measure Internet connectivity and reachability in real-time".  Most of the vantage points are physical devices: probes and "anchors". Our MIRA pod instead hosts the software version of the RIPE Atlas probe. 

RIPE Atlas probe can perform the following tests:
* Ping
* Traceroute
* DNS
* SSL/TLS
* NTP
* HTTP

More details [here](https://atlas.ripe.net/).



