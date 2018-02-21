We provide a virtual machine (VM) with the Ubuntu 16.04 LTS operating system and some common software packages that are useful for the hackathon such as [ROS](http://www.ros.org) and [Gazebo](http://gazebosim.org).

**DISCLAIMER:** During setup of the virtual machine, 3rd party tools and libraries are downloaded.

## Prerequisites

### Hardware requirements
We recommend *at least* 2 CPUs and 8GB RAM for exclusive use of the VM.
**Important:** if you have less than 16GB RAM, you need to run the following command before executing `vagrant up` as described below:
```bash
$ export VBOX_MEMSIZE=4096
```
This gives the VM only 4 GB RAM instead of the default (8GB).

### Setup your computer
Make sure that the VT extensions are activated in the BIOS. For details please refer to instructions of your manufacturer.

*Note to Windows users:* The [Hyper-V feature](https://docs.microsoft.com/en-us/virtualization/hyper-v-on-windows/quick-start/enable-hyper-v) should be *deactivated*.

### Install software
You need to have an up-to-date [Vagrant](https://vagrantup.com/downloads.html) and
[VirtualBox](https://virtualbox.org/wiki/Downloads) installed to use this VM.

*Note to Ubuntu 16.04 users:* The `vagrant` package provided with Ubuntu 16.04
may cause errors when Vagrant plugins are installed. If you encounter problems,
please uninstall the package using `apt remove vagrant` and install
the `deb` package provided at the
[Vagrant downloads page](https://www.vagrantup.com/downloads.html).

Additionally, you need [git](https://git-scm.com) to clone this repository. After installation use
```bash
$ git clone https://github.com/bsinno/bcx18-openADx-examples.git
```
to download the repository containing setup scripts and example code.

## Launching the VM

You can launch the VM by running the following command from the `bcx18-openADx-examples` directory:
```bash
$ vagrant up
```

On first launch, the VM will be provisioned. After downloading and installing several packages and 3D models, it will compile examples for the AD rover. The whole process can take up to *one hour* depending on your internet connection, CPU and RAM. Subsequent launches of the VM will go a lot faster.

If you need to re-provision the VM, for example due to network errors or other
problems, you call either
```bash
$ vagrant provision
```
if the VM is still running, or start the VM using
```bash
$ vagrant up --provision
```
Note that some artifacts of the provisioning are stored in `bcx18-openADx-examples/shared`. The provisioner will use those files which speeds up provisioning. If you encounter problems, however, consider emptying the `shared` directory. 

## Testing your setup
Run
```bash
$ ./start-rover-maze-simulation.sh
```
in your VM to confirm that the setup was successful. You should see a rover in a maze in Gazebo.

## Troubleshooting

### Guest display does not resize or uses low resolution
To fix it, run this command on the host while the guest is running:

```bash
$ vagrant vbguest --do install
$ vagrant reload
```
