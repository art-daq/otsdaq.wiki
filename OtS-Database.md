# OtS Database

## Requirements

1\. The existing CMS database schema and loading tools will not be
reused for the OTS DAQ projects, and a more compact solution will be
developed from scratch. However, a possibility of exporting the OTS DAQ
configuration data to the CMS database instance is not excluded.

2\. The solution should allow reading and writing user defined
configuration data, which are uniquely versioned, and allow tagging them
with version aliases (VA) . Such tagging must be unique within a user
defined configuration type. Multiple version aliases can be assigned to
a particular version of configuration data, and history of such
assignments should be preserved. Each version of configuration data
shall be complete.

3\. Furthermore, the solution should allow building global system
configurations out of several user defined configuration data types, and
allow tagging them (global system configurations) in a way similar to
the user data types. Such tags will be further referred as global system
configuration aliases (GSA). Global system configurations can be build
either directly, where all configuration versions of user defined data
are explicitly specified at the build time; or indirectly, where the GSA
to VA mapping is used to deduce all configuration versions. The latter
case is considered to be primary method of building global system
configurations. To rephrase it, the running configuration is built at
run time using configuration aliases which define the versions and data
that are needed for the running configuration.

4\. Finally, we’d like to explore the possibility of using a schema-less
document oriented database back-end such as MongoDB.


    class ThresholdSettings final : public Configuration <ThresholdSettings>
    {
    public:
      ThresholdSettings()=default;

    private:
       void read(serializer::source_type&) override;
       void write(serializer::target_type&) const override;

    public:
      double val1=0.1;
      double val2=0.1;
      uint32_t val3=1;

      static constexpr const char* version() {return "V1";}
    };

    void useCases()
    {
      using ConfigDataType= ThresholdSettings;
      using GlobalAliasType = GlobalSystemAlias;

      auto config = ManagedConfiguration<ConfigDataType>();

      auto globalConfigAlias = ManagedConfigurationAlias<GlobalAliasType>();

      ///case 1: stores one record
      {
        config().val1=0.5;
        config().val2=0.3;
        config().val3=1;

        config.store();
      }

      ///case 1.1: stores one global config alias
      {

        globalConfigAlias().name="DefaultAlias";

        auto alias= std::string("TestAlias");

        auto configAlias =std::make_tuple(ThresholdSettings::versioned_typename(),alias);    

        globalConfigAlias.assignConfigAlias(std::move(configAlias));

        globalConfigAlias.store();
      }


      ///case 2: finds all records
      {
        auto collection = config.load();  
      }

      ///case 2.1: finds all records using a filter
      {
        auto filter = [](){};
        auto collection = config.load(filter);  
      }

      ///case 3 finds a specific version and assigns an alias 
      {
        auto version = std::string("version");

        auto version_filter =[&version](){ /* set version */}; 
        auto alias= std::string("TestAlias");

        config.load(version_filter);

        config.assignAlias(alias).store();
      }

      ///case 4 finds a specific version by using an alias and adds it to a global configuration 
      {
        auto alias= std::string("TestAlias");

        auto alias_filter =[&alias](){ /* set alias */}; 
        auto globalConfigID = std::string("key1");

        config.load(alias_filter);

        config.addToGlobalConfiguration(globalConfigID).store();
      }

      ///case 5 finds a specific version and marks as deleted
      {
        auto version = std::string("version");
        auto version_filter =[&version](){ /* set version */}; 

        config.load(version_filter);

        config.markDeleted().store();
      }

      ///case 6 finds a specific version and prints global configurations
      {
        auto version = std::string("version");
        auto version_filter =[&version](){ /* set version */}; 

        config.load(version_filter);

        auto globalConfigurations = std::vector<std::string>(config.listGlobalConfigurations());

        for(auto const& globalConfiguration: globalConfigurations)
        std::cout << globalConfiguration << ",";
      }

      ///case 6.1 finds a specific version and prints aliases
      {
        auto version = std::string("version");
        auto version_filter =[&version](){ /* set version */}; 

        config.load(version_filter);

        auto aliases = std::vector<std::string>(config.listAliases());

        for(auto const& alias: aliases)
        std::cout << alias <<",";
      }

      ///case 7 finds a specific version and prints a history of version aliases
      {
        auto version = std::string("version");
        auto version_filter =[&version](){ /* set version */}; 

        config.load(version_filter);

        auto aliasHistory = config.listAliasHistory();

        for(auto const& alias : aliasHistory)
        std::cout << "Name" << std::get<std::string>(alias) << ", AssignedTime" << std::get<std::time_t>(alias)<< "\n";
      }

      ///case 8 builds global system configuration from aliases
      {
        auto alias = std::string("DefaultAlias");
        auto alias_filter =[&alias](){ /* set alias */};

        globalConfigAlias.load(alias_filter);

        auto globalConfigID = globalConfigAlias().nextConfig();

        for (auto configAlias:  globalConfigAlias().configAliases())
        {
          auto name =std::get<GlobalAliasType::CONF_NAME>(configAlias);
          auto alias =std::get<GlobalAliasType::CONF_ALIAS>(configAlias);

          auto config = ManagedConfiguration<Any>(name).unique(alias);

          config.addToGlobalConfiguration(globalConfigID).store();
        }

        globalConfigAlias.store();
      }

    }
