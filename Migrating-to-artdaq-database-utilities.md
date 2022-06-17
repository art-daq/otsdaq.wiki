# Migrating to artdaq database utilities

Here are the steps for migrating from the file based xml configuration
to the *artdaq* database utilities implementation that is based on json
and MongoDB:

\- Setup mrb in the usual way and then build:  
\> mrb b \#building creates an executable “otsdaq_database_migrate”
(source is
otsdaq/test/ConfigurationInterface/otsdaq_database_migrate.cc)  
- Run the executable  
\> otsdaq_database_migrate \#The result will be a migration of your
entire existing xml configuration to the *artdaq* database format.
