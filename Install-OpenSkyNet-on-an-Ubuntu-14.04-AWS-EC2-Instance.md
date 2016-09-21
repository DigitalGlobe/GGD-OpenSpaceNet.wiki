### Set up the EC2 Instance on AWS:
* AMI - Ubuntu Server 14.04 LTS (HVM), SSD Volume Type
* Instance Type - g2.2xlarge
* Storage - At least 50GB
* Once it has initialized SSH into the instance

### Install CUDA:
* Run `sudo apt-get remove --purge nvidia-*` to remove any NVIDIA drivers AWS may have installed
* run `wget http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1404/x86_64/cuda-repo-ubuntu1404_7.5-18_amd64.deb` to download the CUDA debian
* run `sudo dpkg -i cuda-repo-ubuntu1404_7.5-18_amd64.deb` to install the package
* run `sudo apt-get update`
* run `sudo apt-get upgrade -y`
* run `sudo apt-get install -y opencl-headers build-essential protobuf-compiler \
     libprotoc-dev libboost-all-dev libleveldb-dev hdf5-tools libhdf5-serial-dev \
     libopencv-core-dev  libopencv-highgui-dev libsnappy-dev libsnappy1 \
     libatlas-base-dev cmake libstdc++6-4.8-dbg libgoogle-glog0 libgoogle-glog-dev \
     libgflags-dev liblmdb-dev git python-pip gfortran` Note: This is all one command
* run `sudo apt-get clean`
* run ```sudo apt-get install -y linux-image-extra-`uname -r` linux-headers-`uname -r` linux-image-`uname -r` ``` to install the appropriate headers
* run `sudo apt-get install -y cuda`
* run `sudo apt-get clean`
* run `sudo reboot` to load the drivers
* Reconnect to your instance after the reboot has finished

### Installing OpenSkyNet:
Download these files from DropBox:
* OpenSkyNet
* osn_sample_detection_local.sh
* airplane.gbdxm
* atlanta_airport_R1C1.tif

Run `chmod +x OpenSkyNet` and `chmod +x osn_sample_detection_local.sh` to make them executables.

Change the paths in osn_sample_detection_local.sh to match the actual paths of the files

Type `./osn_sample_detection_local.sh` to run OSN

You should now be able to run OSN in GPU mode on an Ubuntu 14.04 AWS EC2 Instance
