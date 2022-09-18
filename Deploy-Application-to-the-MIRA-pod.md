### Step 1 : Install the balena CLI on the local machine

* Follow the [balena CLI installation instructions](https://github.com/balena-io/balena-cli/blob/master/INSTALL.md) to install the balena CLI on the local machine.

By default, the CLI targets the balenaCloud servers at balena-cloud.com and needs to be configured to target the openBalena server instead. Add the following line to the CLI's configuration file, replacing "mydomain.com" with the domain name of the openBalena server:

        balenaUrl: 'mydomain.com'

The CLI configuration file can be found at: ~/.balenarc.yml

### Step 2: Login to openBalena

Run balena login, select Credentials and use the email and password specified during quickstart to login to the openBalena server. At any time, the balena whoami command may be used to check which server the CLI is logged in to.

### Step 3 : Create an application

Create a new application with the balena fleet and create MiraPod (It Can be any name). Select the application's default device type with the interactive prompt. The examples in this guide assume a Raspberry Pi 3.

An application contains devices that share the same architecture (such as ARM or Intel i386) and also contains code releases that are deployed to the devices. When a device is provisioned, it is added to an application but can be migrated to another application at any time. There is no limit to the number of applications that can be created or the number of devices that can be provisioned.

At any time, the server can be queried for all the applications it knows about with the following command:

         balena fleets


