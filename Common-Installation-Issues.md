# Common *otsdaq* Issues:

#### I am getting errors during installation!

> * “Error - quick install, pullProducts” .. this may be due to not having git installed
>  (for example, if you have a fresh Alma Linux 9 or Scientific Linux install) 
> 
>   To install git:  

     yum install git #do as root user

#### When I launch **ots** nothing happens!

> * Try running in verbose mode to make debugging easier:  


    ots -v #to run normal mode in verbose mode

    ots -w -v #to run wiz mode in verbose mode

    ots -h #for help with options

> * Problems with computer hostname $HOSTNAME. The symptom is if you run
> **ots** in verbose and you see the following:  


    AsyncDNSResolver: socket(SOCK_DGRAM) failed: Address family not supported by protocol
    19 Jan 2018 20:54:23.386 [140485997086784] WARN  root <> - Not able to resolve hostnames via DNS on host cd-118418-sl67
    19 Jan 2018 20:54:23.386 [140485997086784] INFO  cd-118418-sl67.p:2015 <> - xdaq version: 04.09.02, compiled on Apr 25 2017 at 16:28:35, 64bit
    19 Jan 2018 20:54:23.389 [140485997086784] FATAL root <> - Caught exception: xdaq::exception::Exception 'Failed to create local context descriptor' raised at init(/usr/local/src/xdaq/baseline13/trunk/daq/xdaq/src/common/ApplicationContextImpl.cc:535);

  

> One way to resolve this is to check /etc/sysconfig/network  


    echo $HOSTNAME #to view current environment variable 
    cat /etc/sysconfig/network #to view file

  
>  
> You can change the hostname in /etc/sysconfig/network or try to force
the variable to change.  
>

    export HOSTNAME=<new hostname> #to set value of variable

#### I can not access the web GUI from a remote machine!

> -   The symptom for this is when you use StartOTS.sh, you point your
>     browser to the URL it prints out, and you can not access the URL
>     from a remote machine. If you are on a virtual machine it may help
>     to change your network adapter to a bridged setting (then the
>     $HOSTNAME help above may be useful). Another culprit may be that
>     your ports are blocked by default on Scientific Linux 6 and 7, so
>     you can unblock a range of ports to use (recommended):



    #(sl7)
    As root, create the xml file /etc/firewalld/services/otsdaq.xml with the following content 

    <?xml version="1.0" encoding="utf-8"?>
    <service>
      <short>OTSDAQ</short>
      <description>OTSDAQ is the Fermilab Off The Shelf Data Acquisition</description>
      <port protocol="tcp" port="2000-2050"/>
    </service>

    ...where 2000-2050 is the port range you want to open

    #Then load this new firewall service

    firewall-cmd --permanent --add-service=otsdaq
    firewall-cmd --reload

…or turn off your firewall (not recommended unless you are on a safe
network to do so!):



    #(sl6)
    service iptables stop #as root, to turn off firewall
    #(sl7)
    systemctl stop firewalld #as root, to turn off firewall

#### My *otsdaq* instance is failing to communicate with external network hardware or remote machines!

-   The symptom for this is when you get timeouts during connection or
    read attempts. If you are on a virtual machine it may help to change
    your network adapter to a bridged setting. Another culprit may be
    that your ports are blocked by default on Scientific Linux 6 and 7,
    so you can unblock a range of ports to use (recommended):


    #(sl7)
    As root, create the xml file /etc/firewalld/services/otsdaq.xml with the following content 

    <?xml version="1.0" encoding="utf-8"?>
    <service>
      <short>OTSDAQ</short>
      <description>OTSDAQ is the Fermilab Off The Shelf Data Acquisition</description>
      <port protocol="tcp" port="2000-2050"/>
    </service>

    ...where 2000-2050 is the port range you want to open

    #Then load this new firewall service

    firewall-cmd --permanent --add-service=otsdaq
    firewall-cmd --reload

> …or turn off your firewall (not recommended unless you are on a safe
network to do so!):


    #(sl6)
    service iptables stop #as root, to turn off firewall
    #(sl7)
    systemctl stop firewalld #as root, to turn off firewall


## Some git notes

> You have a local working area, containing a pointer to a tag in the repository.

Git thinks of files in four "steps"
```
* Unstaged:  files in your local working area.  As well, the local working area has a pointer to a specific branch.
* Staged:  files in your local working area that are ready to be committed.
* Committed:  files in the git area, labeled with a branch
* Pushed:  committed files that are now available to the world
```

To compare code:
```
* git status (compare your "steps" to the specific branch --> if your working area is not up to date, it will tell you.  Also it will tell you if you "can fast forward", in other words, if you are safe to pull)
* git diff <file> (compare, specify conflicts with the specific branch)
* git fetch (change the specific branch to the most recent branch [that others may have updated])
```

To go between steps
```
* git add <file> (takes unstaged files and puts them in the staged area --> it will tell you what it would have to do to bring it up to date with the specific branch)
* git reset HEAD <file> (to unstage)
* git commit -m "comment" (takes staged files and commits them.  Now this has a pointer)
* git pull (pull stuff from repository and, if necessary, merge --> this may result in conflicts!)
* git push (put what is committed into the repository)
```

Less often
```
git branch # (tells you which pointers are available)
git checkout <branch> # (checks out the files in a specific branch --> changes your pointer for that repository to the specified branch)
git stash # (puts changes into a local stack)
git stash pop # (pulls top of the stack back into directory)
git stash drop # (gets rid of the top of the stack)
```

To checkout code as read-only
```
git remote -v  # Get the current URL, will be of the form ssh://p-otsdaq@cdcvs.fnal.gov/cvs/projects/otsdaq
git remote set-url origin http://cdcvs.fnal.gov/projects/otsdaq # Use the project name from above (after /cvs/projects/)
```

By default, push and pull will use origin. To set it up so that the push origin-ssh will use the ssh git path:
```
git remote -v # (tells you what the current remote access rights/urls are)
git remote set-url origin https://github.com/Mu2e/otsdaq_mu2e_calorimeter
git remote set-url origin --push git@github.com:Mu2e/otsdaq_mu2e_calorimeter.git
```