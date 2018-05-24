Presently, the only configuration is the setting of variables in an application config file. These variables are set globally, and available to all pipelines.

```
<configuration>
  <configSections>
    <section name="denina" type="DeninaSharp.Core.Configuration.PipelineConfigSection, DeninaSharp" />
  <configSections>
  <denina>
    <variables>
      <add key="Sql.AllowedConnectionStrings" value="[comma-delimited list of allowed connection strings]" />
      <add key="File.BaseIncludePath" value="[path to include directory, relative to AppDomain root]" />
      <add key="Xml.Transform.XsltExtensionClass" value="[TODO: explain this]" />
      <add key="Http.AllowedDomains" value="[comma-delimited list of allow domains, or "*" for all]" />
    </variables>
  </denina>
<configuration>
```

