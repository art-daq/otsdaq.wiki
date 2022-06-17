# Using and developing otsdaq-web

Currently, the master repository of
otsdaq_web is checked out. If you wish to run the server manually:

    cd ~/mrbots/srcs/otsdaq_web
    git checkout sandbox-stable
    ./watch_server/killServer.sh
    ./watch_server/StartServer.sh
    #output is saved to ./watch_server/OtsServer.log

This script creates a PID file for the node process which will run the
server. If you try to run while the server is already running, an error
will be displayed.

Manually kill the process with

    kill $(cat ./watch_server/OtsServer.pid)

or by simply running the script as shown above.

    killServer.sh

If you want to edit the cron job use this command:

    crontab -e

If you want to edit the Device Picker (choices for the step-by-step
features) menu modify this file:

    Server/device_picker/device_library.json

If you want to edit the Cactus Picker (choices for the firmware library
features) menu modify the cactus folders of the otsdaq-firmware
repository (currently the develop branch is being used).
