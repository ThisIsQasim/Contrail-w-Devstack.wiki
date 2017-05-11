# Install RHOSP and Configure for Contrail

Official instructions can be found [here](http://www.juniper.net/documentation/en_US/contrail3.2/topics/task/installation/install-contrail-redhat-vnc.html)


Setup and provision a RedHat OpenStack environment using official documentation

https://access.redhat.com/documentation/en/red-hat-enterprise-linux-openstack-platform/

To update RHOSP nodes with Contrail information, paste the contents of keystonrc file, or the overcloudrc file if using RedHat Director, in to a file named /etc/contrail/openstackrc

`cat > /etc/contrail/openstackrc <<EOF
#The contents of overcloudrc file
export OS_NO_CACHE=True
export OS_CLOUDNAME=overcloud
export OS_AUTH_URL=http://192.168.11.52:5000/v2.0
export NOVA_VERSION=1.1
export COMPUTE_API_VERSION=1.1
export OS_USERNAME=admin
export no_proxy=,192.168.11.52,192.168.11.52
export OS_PASSWORD=8jNKeRh3jUPa9rFr3TcBdyZxR
export PYTHONWARNINGS="ignore:Certificate has no, ignore:A true SSLContext object is not available"
export OS_TENANT_NAME=admin
EOF`

To copy or create a symlink:

ln -s /root/keystonerc_admin /etc/contrail/openstackrc

Verify that networking service will be provided by Contrail.
Because the networking service will be provided by the Contrail controller, you must disable neutron-server if it is already enabled in the RHOSP nodes.

To check the status of neutron-server:

service neutron-server status

To disable neutron-server:

service neutron-server stop

Update the networking service configuration in nova.conf.
Because the Contrail controller will be providing the Neutron services, you need to change the <controller-ip> and set the Neutron URL.
	
Note: For the <controller-ip>, you can use the first Contrail controller IP address, or the Contrail VIP address if the Contrail services are running in HA mode.
To set the configuration using RHOSP6 or greater:

openstack-config --set /etc/nova/nova.conf neutron url http://<controller-ip>:9696

To set the configuration using RHOSP5:

openstack-config --set /etc/nova/nova.conf DEFAULT neutron_url http://<controller-ip>:9696

Replace the <keystone-ip> with the IP address of the Keystone server, and set up the neutron_admin_auth_url:
openstack-config --set /etc/nova/nova.conf DEFAULT neutron_admin_auth_url http://<keystone-ip>:35357/v2.0

Create the networking service API endpoint, using the <controller-ip> from the previous step.
	
Note: If the API endpoint is currently pointing to the RHOSP node, the existing endpoint must be removed before creating the new API endpoint.
To update the API endpoint:

source /etc/contrail/openstackrc;
keystone endpoint-create --region <openstack-region-name> \
                         --service neutron \
                         --publicurl <http://<controller-ip>:9696> \
                         --adminurl <http://<controller-ip>:9696> \
                         --internalurl <http://<controller-ip>:9696>
To list endpoints (by endpoint-id) :

source /etc/contrail/openstackrc; keystone endpoint-list
To delete an existing endpoint:

source /etc/contrail/openstackrc; keystone endpoint-delete <endpoint-id>
There is a known issue, in some cases, the keystone endpoint-delete results in an error message. If this happens, you must delete the existing endpoint from the database.

	
Caution: Always use extreme caution when deleting items directly from the database.
To delete an existing endpoint from the database:

mysql -u root  -o keystone -e "delete from endpoint where url='http://<rhosp-node-ip>:9696’;”
Restart services:
# service openstack-nova-api restart  
# service openstack-nova-conductor restart  
# service openstack-nova-scheduler restart  
# service openstack-nova-consoleauth restart 
Prepare the Red Hat Enterprise Linux (RHEL) Repositories

The Contrail installation depends on a number of RHEL packages that are hosted in RHEL repositories. These repositories must be enabled. When the Contrail packages are installed, all of the dependent packages are pulled from enabled RHEL repositories and get installed automatically.

Enable the following repositories before installing Contrail controller.

	
Note: In the following, replace <rhosp-version> with your RHOSP version, for example: RHOSP7, Kilo - 7.0, RHOSP6, Juno - 6.0, and so on.
subscription-manager repos --enable=rhel-7-server-extras-rpms

subscription-manager repos --enable=rhel-7-server-rpms

subscription-manager repos --enable=rhel-7-server-<rhosp version>-rpms

For more information about how to subscribe and enable RHEL repositories, use the following Red Hat documentation: How to register and subscribe a system to the Red Hat Customer Portal using Red Hat Subscription-Manager at: https://access.redhat.com/solutions/253273

Prepare the Contrail Install Packages

Contrail is provided in a wrapper package of this form:

contrail-install-packages -<release>-<version>~<sku>.el7.noarch.rpm

Copy the contrail-install-packages to the first Contrail config node.
Install the contrail-install-packages:
yum localinstall --disablerepo=* /path/to/contrail-install-packages-\<release\>-\<version\>~\<sku\>.el7.noarch.rpm

Use setup.sh to set up the contrail_install_repo (directory for all Contrail packages) and install basic required packages such as fabric-utils, python-fabric, and contrail-setup:
/opt/contrail/contrail_packages/setup.sh

Configure the Testbed.py File RHOSP Options

The testbed.py is the configuration file for Contrail installation and provisioning. The RHOSP node is provisioned with Contrail node information by using the Contrail testbed.py.

This section presents the information needed to update the RHOSP options in the testbed.py.

For complete information about configuring all of the options in the testbed.py before provisioning Contrail, see Testbed Definitions File Settings for Deploying Contrail with an Existing OpenStack Node in the Contrail Feature Guide, and refer to the example testbed.py files available in the /opt/contrail/utils/fabfile/testbeds/ directory.

Create the testbed.py file in the first Contrail controller node:
/opt/contrail/utils/fabfile/testbeds/testbed.py

Use the following examples to update the testbed.py with RHOSP information.
In environments where Keystone is deployed outside of Contrail provisioning scripts, use the following example:
#In environments where Keystone is deployed outside of Contrail provisioning
#scripts, you can use the below options
#
# Note :
# "insecure" is applicable only when protocol is https
# The entries in env.keystone override the below options which used
# to be supported earlier :
#  service_token
#  keystone_ip
#  keystone_admin_user
#  keystone_admin_password
#  region_name
#
env.keystone = {
    'keystone_ip'     : '10.xx.xx.xx', # IP Address of the Keystone Server (In case of OpenStack HA, provide OpenStack VIP)
    'auth_protocol'   : 'http',        # Auth Protocol used by Keystone
    'auth_port'       : '35357',       # Auth Port used by Keystone
    'admin_token'   : '$123ABC',  # Admin Token of Keystone
    'admin_user'      : 'admin',       # Admin user name of Keystone
    'admin_password'  : '<password>', # Password of Admin user of Keystone 
    'nova_password'   : '$123DEF', # Password of nova service 
    'neutron_password' : '$123GHI', # Password of networking service 
    'service_tenant  ' : 'services',    # Tenant name of services like nova, neutron, glance...etc.
    'admin_tenant'    : 'admin',      # Tenant name of admin user
    'region_name'     : 'RegionOne',  # OpenStack region to use. Default is RegionOne
    'insecure'        : 'False',      # Insecure option set for Keystone. Default is False
    'manage_neutron'  : 'no',         # Configure neutron user/role in keystone server. Default = 'yes' 
}
In environments where OpenStack services are deployed independently of Contrail, use the following example:
# In environments where OpenStack services are deployed independently
# from Contrail, you can use the following options
# service_token : Common service token for for all services like nova,
#                 neutron, glance, cinder etc
# amqp_host     : IP of AMQP Server to be used in OpenStack
# manage_amqp   : Default = 'no', if set to 'yes' provisions AMQP in OpenStack nodes and
#                 OpenStack services uses the AMQP in OpenStack nodes instead of config nodes.
#                 amqp_host is neglected if manage_amqp is set
#
env.openstack = {
    'service_token' : 4ABC123', # Tenant name of services like nova, neutron, glance...etc.
    'amqp_host' : '10.xx.xx.xx,          # IP of AMQP Server to be used in OpenStack node
    'manage_amqp' : 'no',                 # Manage seperate AMQP for OpenStack services in OpenStack nodes.
    'osapi_compute_workers' : 40,         # Default 40, For low memory system reduce the osapi compute workers thread.
    'conductor_workers' : 40,             # Default 40, For low memory system reduce the conductor workers thread.
}
Update config node options.
#Config node related config knobs
#amqp_hosts : List of customer deployed AMQP servers to be used by config services.
#amqp_port : Port of the customer deployed AMQP servers.
env.cfgm = {
    'amqp_hosts' : ['10.xx.xx.xx],
    'amqp_port' : '5672'           
}
Complete the Installation

Use the following procedure to complete the installation.

Precheck: Verify that all nodes are reachable and correctly updated in the testbed.py file.
To verify that all nodes are reachable:

# fab all_command:”uname –a”

Ensure the command passes, and that it was executed in all nodes.

Copy and install contrail-install-packages to all other nodes, except the RHOSP node.
From the first Contrail controller node, run:

# fab install_pkg_all_without_openstack: </path/to/contrail-install-packages\<release\>-\<version\>~\<sku\>.el7.noarch.rpm>

Upgrade the kernel to ensure that all Contrail nodes are using the recommended kernel version.
To upgrade the kernel:

fab upgrade_kernel_all

Disable IP tables.
Disable IP tables to avoid a known conflict.

To disable the IP tables in all nodes configured in the testbed.py file:

# fab all_command:"iptables --flush"  
# fab all_command:"sudo service iptables stop; echo pass"  
# fab all_command:"sudo service ip6tables stop; echo pass"  
# fab all_command:"sudo systemctl stop firewalld; echo pass"  
# fab all_command:"sudo systemctl status firewalld; echo pass"  
# fab all_command:"sudo chkconfig firewalld off; echo pass"  
# fab all_command:"sudo /usr/libexec/iptables/iptables.init stop; echo pass"  
# fab all_command:"sudo /usr/libexec/iptables/ip6tables.init stop; echo pass"  
# fab all_command:"sudo service iptables save; echo pass"  
# fab all_command:"sudo service ip6tables save; echo pass"  
Install Contrail controller.
Currently your system setup should have the contrail-install-packages on all nodes, a configured testbed.py, and RHOSP on the OpenStack nodes.

To trigger Contrail controller installation on all Contrail nodes:

# fab install_without_openstack

To trigger Contrail controller installation, without nova compute:

fab install_without_openstack:manage_nova_compute=no (To skip nova compute installation)

Optional: Perform interface-related setups.
To create bond interface configurations:

# fab setup_interface

To create static routes in a node:

# fab add_static_route

For more information, see Supporting Multiple Interfaces on Servers and Nodes.

Provision the Contrail controller system
This step modifies the configuration files for each Contrail component and brings up Contrail services.

To provision Contrail controller:

# fab setup_without_openstack

To provision Contrail controller, without nova compute:

fab setup_without_openstack:manage_nova_compute=no (To Skip nova compute service configurations)

Verify the setup.
Use the contrail-status and openstack-status commands to verify the setup status.

# fab all_command:”contrail-status; echo pass”

# fab all_command:”openstack-status”

	
Note: The contrail-status command is not available from the Red Hat OpenStack node.
Notes on Contrail and Red Hat Installation

The following are key points for a successful Contrail installation with Red Hat.

Ensure IP tables are disabled.
To disable IP tables on a single node:

iptables --flush
sudo service iptables stop
sudo service ip6tables stop
sudo systemctl stop firewalld
sudo systemctl status firewalld
sudo chkconfig firewalld off
sudo /usr/libexec/iptables/iptables.init stop
sudo /usr/libexec/iptables/ip6tables.init stop
sudo service iptables save
sudo service ip6tables save
Disable Network Manager.
Network Manager is enabled by default in RHEL, and must be disabled in each target node.

To disable Network Manager:

service NetworkManager stop
chkconfig NetworkManager off
In each enabled interface, disable NM_CONTROLLED in the config file at /etc/sysconfig/network-scripts/ and add the a new configuration:

NM_CONTROLLED=no
ONBOOT=yes
Do not install additional services or packages in the node.
Services such as OVS from RHOSP are not compatible with Contrail services. Additionally, installing unnecessary packages in the Contrail nodes may lead to dependency failures. As an example, some OpenStack packages have different dependencies than those of Contrail. Install only required services and packages in the Contrail nodes.

Always use the recommended kernel version with Contrail nodes.
Check the kernel version before starting the installation.

To see the current kernel version in a node:

   uname -r