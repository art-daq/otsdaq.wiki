# Common *otsdaq* Issues:

#### I am getting errors during installation!

\* “Error - pullProducts” .. this may be due to not having git installed
(for example, if you have a fresh Scientific Linux install)  
\> To install git:  
\>

    yum install git #do as root user

#### When I do StartOTS.sh nothing happens!

\* Try running in verbose mode to make debugging easier:  
\>

    StartOTS.sh -v #to run normal mode in verbose mode

    StartOTS.sh -w -v #to run wiz mode in verbose mode

    StartOTS.sh -h #for help with options

\* Problems with computer hostname $HOSTNAME. The symptom is if you run
StartOTS.sh in verbose and you see the following:  
\>

    AsyncDNSResolver: socket(SOCK_DGRAM) failed: Address family not supported by protocol
    19 Jan 2018 20:54:23.386 [140485997086784] WARN  root <> - Not able to resolve hostnames via DNS on host cd-118418-sl67
    19 Jan 2018 20:54:23.386 [140485997086784] INFO  cd-118418-sl67.p:2015 <> - xdaq version: 04.09.02, compiled on Apr 25 2017 at 16:28:35, 64bit
    19 Jan 2018 20:54:23.389 [140485997086784] FATAL root <> - Caught exception: xdaq::exception::Exception 'Failed to create local context descriptor' raised at init(/usr/local/src/xdaq/baseline13/trunk/daq/xdaq/src/common/ApplicationContextImpl.cc:535);

  
\>  
\> One way to resolve this is to check /etc/sysconfig/network  
\>

    echo $HOSTNAME #to view current environment variable 
    cat /etc/sysconfig/network #to view file

  
\>  
\> You can change the hostname in /etc/sysconfig/network or try to force
the variable to change.  
\>

    export HOSTNAME=<new hostname> #to set value of variable

#### I can not access the web GUI from a remote machine!

-   The symptom for this is when you use StartOTS.sh, you point your
    browser to the URL it prints out, and you can not access the URL
    from a remote machine. If you are on a virtual machine it may help
    to change your network adapter to a bridged setting (then the
    $HOSTNAME help above may be useful). Another culprit may be that
    your ports are blocked by default on Scientific Linux 6 and 7, so
    you can unblock a range of ports to use (recommended):

<!-- -->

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

\>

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

<!-- -->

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

\>

    #(sl6)
    service iptables stop #as root, to turn off firewall
    #(sl7)
    systemctl stop firewalld #as root, to turn off firewall
