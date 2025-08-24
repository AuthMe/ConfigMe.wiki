ConfigMe allows you to use properties of a custom class, referred to as a bean. This is useful when you have
more complicated structures that belong together as a whole, which you'd like to map onto one class.

- [Introduction](#introduction)
  - [Eligible bean types](#eligible-bean-types)
- [Error handling](#error-handling)
- [Using beans within beans](#using-beans-within-beans)
- [Collections](#collections)
  - [Restrictions](#restrictions)
- [Maps](#maps)
- [Saving and loading](#saving-and-loading)
- [Real-life example](#real-life-example)

# Introduction
Let's look at an example. Given the following bean class:

```java
public class Country {
  private String name;
  private int population;

  public String getName() {
    return name;
  }
  public void setName(String name) {
    this.name = name;
  }

  public int getPopulation() {
    return population;
  }
  public void setPopulation(int population) {
    this.population = population;
  }
}
```

The following yml file:
```yml
country:
  name: 'Denmark'
  population: 5614000
neighbor:
  name: 'Sweden'
  population: 9593000
```

and a `SettingsHolder` class:
```java
public class Countries implements SettingsHolder {
  public static final Property<Country> COUNTRY =
    newBeanProperty(Country.class, "country", new Country());

  public static final Property<Country> NEIGHBOR =
    newBeanProperty(Country.class, "neighbor", new Country());
}
```

If we set up a SettingsManager with the above classes and yml file, we'll get the following result:
```java
// Denmark
String countryName = settingsManager.getProperty(Countries.COUNTRY).getName();

// Country object for Sweden
Country neighbor = settingsManager.getProperty(Countries.NEIGHBOR);
int neighborPop = neighbor.getPopulation(); // 9593000
```

## Eligible bean types
By default, ConfigMe supports any Java class that has a zero-args constructor as well as Java records.
For a class with a zero-args constructor, all fields that are not `static` or `transient` are considered as
the class's properties.

# Error handling
As with all other properties, bean properties never resolve to `null`, i.e. when you do
`settingsManager.getProperty(property)` it is guaranteed to never return `null`. If the contents in the YML file cannot
be used to create a bean (e.g. because a field is missing), the default value of the property is used.

You can define a default value in your bean by assigning it directly to a field. For example, if the name of a country
should be optional, we could assign it to an empty string at the beginning:
```java
public class Country {
  private String name = "";
  private int population;

  // getters and setters
}
```

Now if your YML has something like:
```yml
country:
  population: 1234
```

The Countries.COUNTRY property will resolve to a Country object that has an empty name and its population set to 1234. We could also omit the population: since the field is a primitive it will automatically be assigned a value of 0 on initialization.

ConfigMe will never return a bean in which a field is `null`. If it does not succeed to set a field's value, the mapping is considered to have failed and the default object is used. It is therefore important to initialize fields as shown with the country name above if you don't want the absence of one field to make ConfigMe ignore all fields and use the default bean object provided on initialization.

# Using beans within beans
The bean classes can use other bean classes, recursively.
As an example, if we want to add the country's president to our configuration, we can create a `President` class:
```java
public class President {
  private String name;
  private int sinceYear;

  // getters and setters
}
```

We can integrate this new class into the `Country` class:
```java
public class Country {
  private String name;
  private int population;
  private President leader;

  // getters and setters
}
```

Update your YML:
```yml
country:
  name: 'Latvia'
  population: 1957000
  leader:
    name: 'Edgars Rinkēvičs'
    sinceYear: 2023
```

This gives you the opportunity to look up the country's president in your code:
```java
Country country = settingsManager.getProperty(Countries.COUNTRY);
System.out.println(country.getLeader().getName()); // Edgars Rinkēvičs
```

# Collections
You can use collections (such as List and Set) in your beans. For example, we can change the `Country` class to contain
a list of neighbors:
```java
public class Country {
  private String name;
  private int population;
  private List<String> neighbors;

  // getters and setters for all three properties
}
```

Given the YML:
```yml
country:
  name: Denmark
  population: 5614000
  neighbors:
  - Sweden
  - Norway
  - Germany
```

This will create a `Country` object with `getNeighbors()` containing a list of "Sweden", "Norway", "Germany". Again,
if this property should be optional, you can set `private List<String> neighbors = new ArrayList<>();` in the bean class.

## Restrictions
- If fields are collections or maps, they must be declared with a specific type argument, e.g. `List<Country> neighbors`
  but not as `List<?> neighbors` or `List neighbors`.
- Fields with a type more specific than `List` or `Set` are not supported. For instance, `Iterable<String> neighbors`,
  `Collection<String>`, `Set<String>` are fine, but specific types such as `TreeSet<String>` are not.
- You can declare collections of other bean types, e.g. you can have a `List<Country>` field, where `Country` is 
  another bean class. During the mapping process, if an entry in the YML cannot be constructed to a `Country`, the
  entry will not be added to the collection.

# Maps
You can also use `Map` properties in your beans. Only maps with `String` keys are supported, e.g. `Map<String, Integer>` or `Map<String, Country>` are fine, but something like `Map<Integer, Country>` is not supported. Maps are useful when you want to support arbitrary keys in a section, e.g.:
```yaml
country:
  name: Denmark
  population: 123
  neighbors:
    sweden:
      name: Sweden
    norway:
      name: Norway
```
Under `neighbors` you want to support any key that is defined. This is typically the most user-friendly way when you
want to have a dynamic section of a bean type. For the above YML, your bean has to be as follows:
```java
public class Country {
  private String name;
  private int population;
  private Map<String, Country> neighbors = new HashMap<>();

 // getters and setters for all three properties
}

Country country = settingsManager.getProperty(Countries.COUNTRY);
country.getNeighbors(); // Returns map with "sweden" and "norway"
```
If certain keys have a special meaning in your configuration, you should favor individual properties in your class
rather than loading everything into a map. Maps are convenient when you want to allow arbitrary keys which you don't
know beforehand, as in this example.

# Properties based on fields
The properties of a bean are determined by the fields of the Java class. Fields that are `static` or `transient` are
ignored by the mapper. An exception is thrown for `final` non-static fields. By default, the field name is used as
property name in the YAML file. You can override it with the `@ExportName` annotation.
Additionally, you can tell ConfigMe to ignore fields by annotating them with `@IgnoreInMapping`.

Example: saving an object of this class would produce the following YAML.
```java
class State {

  public static final String NAME = "State";
  private int step = 3;
  @ExportName("process-canceled")
  private boolean canceled = false;
  @IgnoreInMapping
  private String currentId = UUID.randomUUID();

}
```

```yaml
step: 3
process-canceled: false
```

## Inheritance
Your beans can extend from other classes. If a field in a parent class has the same name as in a child class, the
parent's field is ignored and will not be considered.

More formally: ConfigMe collects all non-static fields of a bean class and its parents. If two fields have the same
name, the lower one in the inheritance hierarchy wins. Annotations like `@ExportName` and `@IgnoreInMapping` are only
applied after the initial collection, so a child class can un-ignore a field by redefining it:

```java
class Region {
  private String name;
  @IgnoreInMapping
  private long surface;
}

class Country extends Region {
  // Redefine field without @IgnoreInMapping so ConfigMe considers it
  private long surface;
}
```

It is not recommended to introduce fields with the same name as in a parent class as it can quickly become
confusing to the reader.

# Saving and loading
You may observe some non-intuitive behavior when working with bean properties.

The value you retrieve from `SettingsManager#getProperty(BeanProperty)` will always be the same object as long as you
don't reload. However, if you change the bean property, it is recommended to explicitly call
`SettingsManager#setProperty` to make your intention clear and to future-proof it.

As with other properties, remember that the settings manager might provide the default value to you! In such cases, you
probably don't want to change the actual default value but make a copy of it first.

# Real-life example
[CommandSettingsHolder](https://github.com/AuthMe/AuthMeReloaded/blob/master/src/main/java/fr/xephi/authme/settings/commandconfig/CommandSettingsHolder.java),
which declares a bean property of type
[CommandConfig](https://github.com/AuthMe/AuthMeReloaded/blob/master/src/main/java/fr/xephi/authme/settings/commandconfig/CommandConfig.java)

---
Navigation

||||
|---|---|---|
|« [Migration service](Migration-service)|**Bean properties**|[Custom property types](Custom-property-types) »|