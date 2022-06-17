# Accessing VM ots with browser on the host machine

On VM, Edit as root to get access from browser on host machine

    su #otsdaq2018
    ifconfig -a #ipaddress of nat, probably 10.0.2.15
    vi /etc/hosts #or nano text editor

    #Add to hosts file IP otsdaq and remove otsdaq from localhost 
    127.0.0.1    localhost localhost.localdomain localhost4 localhost4.localdomain4 ###### DELETE otsdaq  #### from here
    ::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
    10.0.2.15   otsdaq ### ADD here ###

    #then shutdown VM (do not just halt it ==> memory can get corrupt) and restart

When VM is back do the usual startup, for example:

    cd mrb-otsdaq-base
    . setup_ots.sh
    ots -w #run wiz mode

Then connect on host machine to:
http://127.0.0.1:2015/urn:xdaq-application:lid=290/Verify?code=fa37#1
