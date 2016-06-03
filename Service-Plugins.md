Plugins for specific streaming services. Each plugin is called by whenever the local database needs to be updated. They are responsible for fetching data from their foreign APIs, parsing this data, then performing two main functions with that data:

  - Call the core notifier service for each channel in its watch list, which will determine against the plugin's parsed data if the channel is online and take the proper notification actions.
  - At the end of the function, add it's JSON array of online channel objects to the database to be saved.

Ideally, all service specific logic (config value checks, service related naming, etc) should be contained within the service function.