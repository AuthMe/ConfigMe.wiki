This page briefly introduces at the main classes that you will be working with. See the
[architecture overview](Architecture-overview) for an in-depth discussion of all the classes.

![Class overview](https://jalu.ch/ext/configme/class_overview.png)

- The **ConfigurationData** contains all properties that should be in your application's configuration file.
  The configuration data is created from **SettingsHolder** classes, which we'll discuss in the next paragraph.
- The **PropertyResource** allows to read from a file and to write to it. This wraps a file like a config.yml,
  which users will be able to edit to configure your application.
- The **MigrationService** is optional and can help detect older versions of your configuration as it evolves. For
  instance, it can move a property from an old path to a newer one without losing the configured value. This will be
  discussed later on in [Migration service](Migration-service).

## Settings holder classes
All properties that make up your configuration are defined in `SettingsHolder` classes. It's an interface that your
classes should extend which signals to ConfigMe that it contains properties it has to pick up on.
The properties are defined as constants. Example:

```java
public class TitleConfig implements SettingsHolder {

    public static final Property<String> TITLE_TEXT =
        new StringProperty("title.text", "-Default-");

    public static final Property<Integer> TITLE_SIZE =
        new IntegerProperty("title.size", 10);

    private TitleConfig() {
        // prevent instantiation
    }
}
```

Each property is defined by the path it is saved under in the file and the default value to use if it is absent or
invalid in the configuration file.

## Settings manager
The `SettingsManager` is the only class you need to interact with once you've created it. It allows you to
look up a property's value and to change it; you can also save and reload the entire configuration with it.
As first step, if we want to read from a YML file, we just need to provide our SettingsHolder classes to create a
settings manager by using the `SettingsManagerBuilder`:

```java
SettingsManager settingsManager = SettingsManagerBuilder
  .withYamlFile(new File("config.yml"))
  .configurationData(PluginSettings.class)
  .create();
```

This takes care of creating a `ConfigurationData` instance for us and passes it to the settings manager as it
creates it.

The settings manager is ready to be queried for the properties' values as soon as it's returned from the builder:
```java
String name = settingsManager.getProperty(PluginSettings.NAME);
int textSize = settingsManager.getProperty(PluginSettings.TEXT_SIZE);
```

Property values can be modified and the whole configuration saved with the settings manager, too:
```java
private void incrementTextAndSave() {
  int textSize = settingsManager.getProperty(PluginSettings.TEXT_SIZE);
  settingsManager.setProperty(PluginSettings.TEXT_SIZE, textSize + 1);
  settingsManager.save();
}
```
