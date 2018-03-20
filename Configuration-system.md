# Configuration system

Orion uses [Configurate](https://github.com/SpongePowered/configurate) library and HOCON for configurations.

## Configuration file locations

Configuration files are in `/modconfigs/<modname>.cfg`. Right now only one configuration file is supported, I think that it'll be sufficient for now as this modding platform isn't quite popular

## How to add configuration to my mod?

Orion uses [ObjectConfigurationLoader](https://github.com/OrionMinecraft/Orion/blob/master/OrionAPI/src/main/java/eu/mikroskeem/orion/api/configuration/ObjectConfigurationLoader.java) to map and serialize config from/to configuration file conveniently.

Instance of ObjectConfigurationLoader is injected to your plugin using Guice, you just have to add `@Inject private ObjectConfigurationLoader<YourConfigClass> config` to your class.

Own configuration class can be specified in [OrionMod](https://github.com/OrionMinecraft/Orion/blob/master/OrionAPI/src/main/java/eu/mikroskeem/orion/api/annotations/OrionMod.java) annotation.

Configuration file base node is got from lowered case class name, unless you add [ConfigurationBaseNode](https://github.com/OrionMinecraft/Orion/blob/master/OrionAPI/src/main/java/eu/mikroskeem/orion/api/annotations/ConfigurationBaseNode.java) annotation, which will override that.

### Example
Mod class:

```java
@OrionMod(id = "foo", configurationClass = FooConfig.class)
public final class Foo {
    @Inject
    private ObjectConfigurationLoader<FooConfig> configurationLoader;

    @Inject
    private Logger logger;
    
    @Subscribe
    public void on(ModConstructEvent e) throws Exception {
        // Load & save to load configuration and then populate configuration file with new nodes (if not present in file)
        configurationLoader.load();
        configurationLoader.save();

        // Log message
        logger.info(configurationLoader.getConfiguration().logMessage);
    }
}
```

Configuration class:
```java
@ConfigSerializable
@ConfigurationBaseNode("foo") // Optional
public final class FooConfig {
    @Setting(value = "log-message", comment = "Message to log into console on mod construct")
    public String logMessage = "Orion rocks!";
}
```

And resulting configuration file:
```hocon
foo {
    # Message to log into console on mod construct
    log-message="Orion rocks!"
}
```