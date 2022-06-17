# ARTDAQSupervisor Parameters

The following parameters are supported by ARTDAQSupervisor, and are
written to the generated *artdaq_daqinterface* boot.txt file. (See
[[artdaq-utilities:artdaq-daqinterface]])

-   “partition” — Sets DAQINTERFACE_PARTITION_NUMBER environment
    variable, defaults to 0
-   “log_directory” — Defaults to “$OTSDAQ_LOG_DIR”
-   “record_directory” — Defaults to
    “$USER_DATA/ARTDAQConfigurations/run_records”
-   “package_hashes_to_save” — Defaults to “\[artdaq\]”
-   “productsdir_for_bash_scripts” — Defaults to “$OTS_PRODUCTS”
-   “boardreader_timeout” — Defaults to 30
-   “eventbuilder_timeout” — Defaults to 30
-   “datalogger_timeout” — Defaults to 30
-   “dispatcher_timeout” — Defaults to 30
-   “max_fragment_size_bytes” — Defaults to 1048576
-   “transfer_plugin_to_use” — Defaults to “Autodetect”
-   “all_events_to_all_dispatchers” — Defaults to true
-   “data_directory_override” — Defaults to “$ARTDAQ_OUTPUT_DIR”
-   “max_configurations_to_list” — Defaults to 10
-   “disable_unique_rootfile_labels” — Defaults to false
-   “use_messageviewer” — Defaults to false
-   “fake_messagefacility” — Defaults to false
-   “advanced_memory_usage” — Defaults to false
-   “disable_private_network_bookkeeping” — Defaults to false
-   “allowed_processors” — Defaults to “”, which is an invalid
    configuration. “0-999” works, too. Note this sets a taskset for ALL
    ARTDAQ processes, on all nodes (ex. “1,2,5-7”)
