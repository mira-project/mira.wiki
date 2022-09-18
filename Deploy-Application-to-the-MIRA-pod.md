Step 1 : Install the balena CLI on the local machine

* Follow the [balena CLI installation instructions](https://github.com/balena-io/balena-cli/blob/master/INSTALL.md) to install the balena CLI on the local machine.

By default, the CLI targets the balenaCloud servers at balena-cloud.com and needs to be configured to target the openBalena server instead. Add the following line to the CLI's configuration file, replacing "mydomain.com" with the domain name of the openBalena server:

        balenaUrl: 'mydomain.com'

The CLI configuration file can be found at: ~/.balenarc.yml

Step 2 : [Login to openBalena](https://www.balena.io/open/docs/getting-started/#Login-to-openBalena)
 * Issue the following command and press Enter

       balena login
* Then Select Credentials. Use the credentials you used to install openBalena. A success message will show.

Step 3 : 

