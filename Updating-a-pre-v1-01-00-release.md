# Updating a pre-v1_01_00 release

Because of the volume of changes made at the v1_01_01 release, certain
extra steps are necessary for updating from an older release to v1_01_01
(before January 2017).

The easiest method to updating is to start from scratch (you can always
copy your custom pieces back in after the install). To install from
scratch, move your current installation to a backup folder, and follow
the instructions found here:  
[[SL6-7 Install as a User]]

If you want to try to preserve and update your current installation,
then read on.

These instructions should be executed from your products directory (For
the virtual machine, this is /opt/products):

    wget http://scisoft.fnal.gov/scisoft/bundles/tools/pullProducts && chmod +x pullProducts
    ./pullProducts . slf6 otsdaq-v2_01_00 s64-e15 prof # Use slf7 if on sl7/centos7
    rm -f *.bz2 *.txt

These instructions should be executed from your otsdaq installation
directory (For the virtual machine, this is /opt/otsdaq-mrb-base):

    #source /path/to/products/directory/setup
    unsetup_all
    setup mrb
    mv srcs{,.bak} #this will back up all your source code to srcs.bak
    rm -rf localProducts*
    export MRB_PROJECT=otsdaq_demo
    mrb newDev -f -q s46:e10:prof
    source localProducts*/setup
    cd srcs
    mrb gitCheckout -d otsdaq_demo https://github.com/art-daq/otsdaq_demo.git
    mrb z
    mrbsetenv
    mrb b

This procedure will result in a “vanilla” otsdaq_demo installation. You
may have to copy any changed source files or configuration data from
srcs.bak in your main directory.

## Details to worry about it:

If you wrote any custom code, you probably did it in srcs/otsdaq_demo,
and the above commands move that to srcs.bak/otsdaq_demo. User specific
data is stored in two places:  
$USER_DATA and $ARTDAQ_DATABASE_URI. You can echo these environment
variables to see where they point.

If you do NOT care about any of your old user settings (i.e. $USER_DATA)
or configuration data (i.e. $ARTDAQ_DATABASE_URI), then it is easy to
get to a working starting point. If you do care, then there are many
pitfalls and it will likely be easier to just organize a time with an
otsdaq developer to help you update.

If you do NOT care, follow these instructions to arrive at a working
starting point - these instructions will replace your User Data and
database folder with the starting point versions from the ‘First Demo’
tutorial:

-   The following instructions will replace your $USER_DATA folder with
    the starting point user data folder from the ‘First Demo’ tutorial:
        #... you must already have ots setup (i.e. $USER_DATA must point to the right place).. if you are using the virtual machine, this happens automatically when you start up the VM.

        #download get_tutorial_data script
        wget goo.gl/lryGG9 -O get_tutorial_data.sh

        #change permissions so the script is executable
        chmod 755 get_tutorial_data.sh

        #execute script
        ./get_tutorial_data.sh

<!-- -->

-   The following instructions will replace your $ARTDAQ_DATABASE_URI
    folder with the starting point user database folder from the ‘First
    Demo’ tutorial:
        #... you must already have ots setup (i.e. $ARTDAQ_DATABASE_URI must point to the right place).. if you are using the virtual machine, this happens automatically when you start up the VM.

        #download get_tutorial_data script
        wget goo.gl/yEhbY4 -O get_tutorial_database.sh

        #change permissions so the script is executable
        chmod 755 get_tutorial_database.sh

        #execute script
        ./get_tutorial_database.sh

## Nitty-gritty details to worry about it:

If you do care about what’s in your $DATA and $ARTDAQ_DATABASE_URI,
then, again, there are many pitfalls. Here are some notes to help us all
navigate them:

\> 1. Your $USER_DATA folder may be out of date. It’s possible that just
replacing $USER_DATA/XDAQConfigurations is sufficient. Your table
definitions might also be old. In this case you will have to replace
$USER_DATA/ConfigurationInfo. Getting these folders from the tutorial
user data is a good route to go.  
\> 2. Your database is very likely out of data (there were new features
added that require a migration). Here is how you migrate:

    migrate_database --help #to see options
    migrate_database -u $ARTDAQ_DATABASE_URI #to migrate your database
    mv $(echo ${ARTDAQ_DATABASE_URI} | cut -d':' -f2) $(echo ${ARTDAQ_DATABASE_URI} | cut -d':' -f2)_premigrated
    mv $(echo ${ARTDAQ_DATABASE_URI} | cut -d':' -f2)_migrated $(echo ${ARTDAQ_DATABASE_URI} | cut -d':' -f2) #to move the migration result to the active database location

  
\> 3. Your Context Group could be missing tables, which will cause
errors when you activate. The Context group has been redefined to
require 7 tables (e.g. in December 2016, it was only 4). If you do care
about your database, you must add tables to your Context group (follow
the warnings and add empty tables for the tables you are missing).
