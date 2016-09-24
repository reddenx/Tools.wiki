# SMT.Utilities.Configuration
## Reason
Configuration manager can be a pain to use in getting arbitrary strings from a configuration file.  This utility simply populates object values during instantiation.
## Setup
To use this utility, you must create an object that inherits from `SMT.Utilities.Configuration.ConfigurationBase`.  Then any field or property that has public or protected write (supports readonly fields) can be populated using the `SMT.Utilities.Configuration.AppSettingsAttribute` for appsettings and `SMT.Utilities.Configuration.ConnectionStrings`.