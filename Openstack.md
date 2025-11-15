Openstack is an open source cloud stack for running scalable VMs, containers, and applications over a distributed environment.

# Microstack

## Installation and Initial Access
Run `sudo snap install microstack --devmode --beta` to download and install the snap image. Once the image is installed run `sudo microstack init --auto --control` to start the environment. This can take some time (~15-20 minutes) so grab a cup of coffee. 

Once the instance is up, access the web portal over 10.20.20.1. To get the default password, run `sudo snap get microstack config.credentials.keystone-password`. Use that password with the username `admin`. 

Test the environment by starting a test VM. Run `microstack launch cirros --name test` to create a test image. This image can take some time to start up so again grab another cup of coffee and come back after a little. If you want to check the status of the instance, go to the web portal then on the right side bar, click Compute>instances. You should see your test instance. Click the name then click console. Wait for the login prompt. Once you have that go back to your terminal and run the ssh command that it advised. The default password is `gocubsgo`. 