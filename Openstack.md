Openstack is an open source cloud stack for running scalable VMs, containers, and applications over a distributed environment.
# OpenStack

## Installation and Initial Access
To install OpenStack, run `sudo snap install openstack`. Next, in order to prepare the system, generate and run the prepare node script with the onliner `sunbeam prepare-node-script --bootstrap | bash -x && newgrp snap_daemon`. This script will install all of the required packages and snaps and make any necessary configuration changes to run OpenStack. This may take some time (~15-20 minutes). Once complete, I could then bootstrap sunbeam with `sunbeam cluster bootstrap --accept-defaults --role control,compute,storage` (This again may take some time).

# Microstack
Initially, we were going to run a minimal distribution of OpenStack for small development environments called Microstack. Unfortunately, after I had completed milestone 8, I found out that this did not work for other students. This was because Microstack was very recently deprecated and does not function on later ubuntu distributions. As a result milestone 8 was re-written and we are moving to a traditional open stack install. 

## Installation and Initial Access
Run `sudo snap install microstack --devmode --beta` to download and install the snap image. Once the image is installed run `sudo microstack init --auto --control` to start the environment. This can take some time (~15-20 minutes) so grab a cup of coffee. 

Once the instance is up, access the web portal over 10.20.20.1. To get the default password, run `sudo snap get microstack config.credentials.keystone-password`. Use that password with the username `admin`. 

Test the environment by starting a test VM. Run `microstack launch cirros --name test` to create a test image. This image can take some time to start up so again grab another cup of coffee and come back after a little. If you want to check the status of the instance, go to the web portal then on the right side bar, click Compute>instances. You should see your test instance. Click the name then click console. Wait for the login prompt. Once you have that go back to your terminal and run the ssh command that it advised. The default password is `gocubsgo`. 