### Step 1 : Install the balena CLI on the local machine

* Follow the [balena CLI installation instructions](https://github.com/balena-io/balena-cli/blob/master/INSTALL.md) to install the balena CLI on the local machine.

By default, the CLI targets the balenaCloud servers at balena-cloud.com and needs to be configured to target the openBalena server instead. Add the following line to the CLI's configuration file, replacing "mydomain.com" with the domain name of the openBalena server:

        balenaUrl: 'miraproject.org'

The CLI configuration file can be found at: ~/.balenarc.yml

### Step 2: Login to openBalena

Run ``balena`` login, select Credentials and use the email and password specified during quickstart to login to the openBalena server. At any time, the balena whoami command may be used to check which server the CLI is logged in to.

### Step 3 : Create an application

Create a new application with the balena fleet and create MiraPod (It Can be any name). Select the application's default device type with the interactive prompt. The examples in this guide assume a Raspberry Pi 3.

An application contains devices that share the same architecture (such as ARM or Intel i386) and also contains code releases that are deployed to the devices. When a device is provisioned, it is added to an application but can be migrated to another application at any time. There is no limit to the number of applications that can be created or the number of devices that can be provisioned.

At any time, the server can be queried for all the applications it knows about with the following command:

         balena fleets

### Step 4: Provision a new device

Once we have an application, it’s time to start provisioning devices. To do this, first, download a balenaOS image from [balena.io](https://balena.io/os/#download). Pick the development image that is appropriate for your device.

Unzip the downloaded image and use the balena CLI to configure it:

      balena os configure ~/Downloads/raspberrypi3-2.103.1+rev1-v14.0.14.img --fleet MiraPod

Flash the configured image to an SD card using [Etcher](https://balena.io/etcher). Insert the SD card into the device and power it on. The device will register with the openBalena server and after about two minutes will be respectable:

         balena devices

### Deploy a project

Application release images are built on the local machine using the balena CLI. Ensure the root certificate has been correctly installed on the local machine, as discussed above.

The docker-compose file is found here. Clone into a directory, cd into it then build and deploy the project with:

        balena deploy myApp --logs

The project will have been successfully built when a friendly unicorn appears in the terminal:






			     \
			      \\
			       \\
			        >\/7
			    _.-(6'  \
			   (=___._/` \
			        )  \ |
			       /   / |
			      /    > /
			     j    < _\
			 _.-' :      ``.
			 \ r=._\        `.
			<`\\_  \         .`-.
			 \ r-7  `-. ._  ' .  `\
			  \`,      `-.`7  7)   )
			   \/         \|  \'  / `-._
			              ||    .'
			               \\  (
			                >\  >
			            ,.-' >.'
			           <.'_.''

This command packages up the local directory, create a new Docker image from it and pushes it to the openBalena server. In turn, the server will deploy it to all provisioned devices, and within a couple of minutes, they will all run the new release. Logs can be viewed with:

       balena logs <device ID> --tail

## Next steps
* Try out [local mode](https://www.balena.io/docs/learn/develop/local-mode), which allows you to build and sync code to your device locally for rapid development.
* Develop an application with [multiple containers](https://www.balena.io/docs/learn/develop/multicontainer) to provide a more modular approach to application management.
* Manage your device fleet with the use of [configuration](https://www.balena.io/docs/learn/manage/configuration/) and [environment](https://www.balena.io/docs/reference/balena-cli/#envs) variables.
* Explore our [example projects](https://balena.io/blog/tags/etcher-featured/) to give you an idea of more things you can do with balena.
* If you find yourself stuck or confused, help is just [a click away](https://www.balena.io/support).
* Pin selected devices to selected code releases using [sample scripts](https://github.com/balena-io-examples/staged-releases).
* To change the superuser password after setting the credentials, follow this [forum post](https://forums.balena.io/t/upate-superuser-password/4738/6).