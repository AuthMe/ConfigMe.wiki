TODO:

```
SettingsManagerBuilder ->
SettingsManager - ConfigurationData - PropertyBuilder - SettingsHolder
                - PropertyResource
                       - PropertyReader
                - MigrationService - PlainMigrationService

Property
  - BaseProperty
    - TypeBasedProperty
    - ArrayProperty
    - InlineArrayProperty
    - ListProperty
    - MapProperty
  - OptionalProperty
-> PropertyValue

Mapper
  - BeanDescriptionFactory
  - LeafValueHandler
```