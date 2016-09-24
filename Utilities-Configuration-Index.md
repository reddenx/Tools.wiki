# SMT.Utilities.Configuration
## Reason
Configuration manager can be a pain to use in getting arbitrary values from a configuration file.  This utility simply populates object values during instantiation.  I use this as an easy way to implement configuration interfaces without much boilerplate.
## Setup
To use this utility, you must create an object that inherits from `SMT.Utilities.Configuration.ConfigurationBase`.  Then any field or property that has public or protected write (supports readonly fields) can be populated using the `SMT.Utilities.Configuration.AppSettingsAttribute` for appsettings and `SMT.Utilities.Configuration.ConnectionStrings` for connection strings (this only takes the ConnectionString value out of the connection strings).
## Error Messaging
Any missing entries in the config or type mismatches will be thrown as `System.Configuration.ConfigurationErrorsException` detailing what configurations are missing or failed to convert.  Support for defaults are planned eventually.
## Examples
**Example class:**

    public class TestConfigClass : ConfigurationBase
    {
        [AppSettings("Test1")]
        public readonly int ATestIntegerField;

        [AppSettings("Test2")]
        public readonly bool ATestBooleanField;

        [AppSettings("Test3")]
        public readonly string ATestStringField;

        [AppSettings("Test4")]
        public int TestIntegerProperty { get; protected set; }

        [AppSettings("Test5")]
        public bool TestBooleanProperty { get; protected set; }

        [AppSettings("Test6")]
        public string TestStringProperty { get; protected set; }

        [ConnectionString("TestDataConnectionString")]
        public readonly string TestConnectionStringField;

        [ConnectionString("TestDataConnectionString")]
        public string TestConnectionStringProperty { get; protected set; }
    }

**Example Configuration:**

<pre><code>
  &lt;?xml version="1.0" encoding="utf-8" ?&gt;
  &lt;configuration&gt;
    &lt;connectionStrings&gt;
      &lt;add name="TestDataConnectionString" connectionString="Data Source=C:\dev\DataSources\TestData.sdf"/&gt;
    &lt;/connectionStrings&gt;
    &lt;appSettings&gt;
      &lt;add key="Test1" value="123"/&gt;
      &lt;add key="Test2" value="true"/&gt;
      &lt;add key="Test3" value="I'm a string"/&gt;
      &lt;add key="Test4" value="456"/&gt;
      &lt;add key="Test5" value="false"/&gt;
      &lt;add key="Test6" value="I'm another string"/&gt;
    &lt;/appSettings&gt;
  &lt;/configuration&gt;
</code>
</pre>