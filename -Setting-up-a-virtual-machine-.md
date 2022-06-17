# Setting up a virtual machine

Go to the following website and download the latest applicable version
VirtualBox and follow the  
installation prompts:

https://www.virtualbox.org/wiki/Downloads

Instructions for installing Fermi Scientific Linux 6 or 7 can be found
here:  
https://www.scientificlinux.org/at-fermilab/

## Install system dependencies

    #make sure you have a network connection before you start (e.g. open a web browser)
    #   ... to access the graphic network settings window navigate like so: Applications --> System Tools --> Network 

    sudo yum install git libuuid-devel openssl-devel #as root for basic tools
    sudo yum install -y gcc kernel-devel make #as root for compiling
    sudo yum install lsb #as root for lsb_release
    sudo yum install kde-baseapps #as root for kdialog

## Install CVMFS client:

https://twiki.grid.iu.edu/bin/view/Documentation/Release3/InstallCvmfs  
https://cernvm.cern.ch/portal/filesystem

    sudo yum install -y epel-release osg-release
    sudo yum install -y osg-oasis

Edit /etc/fuse.conf to have the line “user_allow_other” uncommented  
Add CVMFS auto mount configuration:

    echo "/cvmfs /etc/auto.cvmfs" >/etc/auto.master.d/cvmfs.autofs

  
Edit /etc/cvmfs/default.local: (Note that the CVMFS_QUOTA_LIMIT controls
how much data is cached locally.)

    CVMFS_REPOSITORIES="`echo $((echo oasis.opensciencegrid.org;echo cms.cern.ch;ls /cvmfs)|sort -u)|tr ' ' ,`"
    CVMFS_QUOTA_LIMIT=20000
    CVMFS_HTTP_PROXY=DIRECT

  
Enable autofs on boot: `systemctl enable autofs` (SL7) or
`chkconfig autofs on` (SLF6)

Notes for using **OTSDAQ** in a **Virtual Machine**

    # you need to add 'components' for "default" Configuration GUI:
    # change to srcs folder ('cd srcs/')
    cp -r /home/wicz/Desktop/otsdaq-base/srcs/otsdaq/tutorial_data/NoGitData_tutorial_first_demo_v2/ /home/wicz/Desktop/otsdaq-base/srcs/otsdaq_demo/NoGitData
    cp -r /home/wicz/Desktop/otsdaq-base/srcs/otsdaq/tutorial_data/databases_tutorial_first_demo_v2/ /home/wicz/databases


    #For SL6
    #Turn off firewall in virtual machine to display OTSDAQ in "localhost" machine browser:
    service iptables stop #as root
    chconfig iptables off #as root

    #hosts file (/etc/hosts) needs to be edited to set host name
    127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
    ::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
    10.0.2.15   otsdaq-6


    #For SL7
    #Turn off firewall in virtual machine to display OTSDAQ in "localhost" machine browser:
    systemctl stop firewalld #as root
    systemctl disable firewalld #as root

    #hosts file (/etc/hosts) needs to be edited to set host name
    127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
    ::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
    10.0.2.15   otsdaq-7

## Proceed to the User Install instructions:

[[SL6-7 Install as a User]]
