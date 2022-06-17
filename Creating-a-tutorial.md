# Creating a tutorial or snapshot

-   Tutorial data and Snapshot data is saved on otsdaq.fnal.gov and
    changes are tracked in the repo otsdaq-data
-   In otsdaq-data/tutorial_data there is a script for creating
    tutorials (and also snapshots)

<!-- -->

-   To create a tutorial from your current Data and databases folder:
        ./create_tutorial_zips.sh --tutorial first_demo --version v2_2 --repo ~/ots/srcs/otsdaq/tutorial_data --data ~/ots/NoGitData --database ~/databases

<!-- -->

-   To create a snapshot from your current Data and databases folder:
        ./create_user_snapshot.sh --snapshot a --data ~/ots/NoGitData --database ~/databases
