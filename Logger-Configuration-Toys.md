Turning logger on/off in Netbeans RCP applications is very cumbersome, as the Netbeans Platform lacks a mechanism for easy logger level configuration.

As described in the article [Logging in NetBeans](http://bits.netbeans.org/dev/javadoc/org-openide-util/org/openide/util/doc-files/logging.html), one may use:

* One command line argument for each logger as `-J-Dname.of.the.Logger.level=100` for _default_options_ property within the `/etc/branding.conf` file of your application. 
* Programmatic configuration of each logger as `System.setProperty("name.of.the.Logger.level", "100");`

The first alternative requires joining all logger configuration into a big single line, mixed with other unrelated configuration. It does not favor readability and organization. Further, numeric values are less intuitive than their respective known Level constants.

The second alternative requires recompiling the application, which is absolutely out of question for an already deployed application. 

## How it works

The Useful-Toys _Platform_ module overrides the default logger configuration with properties loaded from more convenient sources: the layer.xml and the logger.properties file within the user configuration directory.

## How to use

Add the Useful-Toys Suite to your application. Ensure that the _Platform_ module is enabled.

## How to configure

#### Configuration through logger.properties file

The most convenient approach is the logger `logger.properties` file within the user configuration directory. This approach takes precedence over all other alternatives described on this page.

Each logger is configured as a property key/value pair:
```
name.of.the.logger=info
name.of.the.otherlogger=debug
```

The property name matches the logger name. The value is one of [Level](http://docs.oracle.com/javase/8/docs/api/java/util/logging/Level.html): `OFF`, `SEVERE`, `WARNING`, `INFO`, `CONFIG`, `FINE`, `FINER`, `FINEST`, `ALL`. LOG4J and SLF4J values are accepted, too: `DEBUG`, `ERROR`, `FATAL`, `TRACE`, `WARN`.

The `.level` suffix is also accepted as used by [LogManager](https://docs.oracle.com/javase/8/docs/api/java/util/logging/LogManager.html):
```
name.of.the.logger.level=info
name.of.the.otherlogger.level=debug
```

For your convenience, if the file does not exist, it will be created automatically. After installing your RCP application, this file is typically found at `C:\Users\UserName\AppData\Roaming\branding\config\logger.properties`. During debug sessions, this file is typically found at `application-source\build\testuserdir\config\logger.properties`. Note that the user configuration directory may have been overridden by the `--userdir` command line option or by the `default_userdir` property within the `/etc/branding.conf` file of your application. 

#### Configuration at command line

Netbeans RCP original logger configuration at command line still works. For each logger, add `-J-Dname.of.the.Logger.level=100` to command line or to `default_options` property within the `/etc/branding.conf` file of your application. This is not recommended anymore.

####  Configuration through layer.xml

The layer.xml file is a convenient repository for runtime configuration. Read more at [Netbeans FAQ](http://wiki.netbeans.org/DevFaqModulesLayerFile).

Each logger is configured as an attribute of the `Logger` file object. The value is one of [Level](http://docs.oracle.com/javase/8/docs/api/java/util/logging/Level.html): `OFF`, `SEVERE`, `WARNING`, `INFO`, `CONFIG`, `FINE`, `FINER`, `FINEST`, `ALL`. LOG4J and SLF4J values are accepted, too: `DEBUG`, `ERROR`, `FATAL`, `TRACE`, `WARN`.

Example from a module `layer.xml` file:
```
<filesystem>
    ...
    <folder name="Logger">
        <attr name="name.of.the.Logger" stringvalue="fine" />
        ...
    </folder>
    ...
</filesystem>
```

The logger configuration within `layer.xml` overrides previous configuration from command line. It is recommended for each module to provide a layer.xml with default configuration for it's own loggers. This configuration is build statically and immutably into the application, but may be overridden by following approaches:
* `logger.properties` file (described above).
* External layer.xml files (see ArgumentUrlLayer and SystemPropertyUrlLayer)
* ugly `.attrs` file (not recommended)

Netbeans Platform natively stores changes to the immutable layer.xml into the `.attrs` file, found within the user configuration directory. 

Example of `.attrs` file:
```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE attributes PUBLIC "-//NetBeans//DTD DefaultAttributes 1.0//EN" "http://www.netbeans.org/dtds/attributes-1_0.dtd">
<attributes version="1.0">
    <fileobject name="">
        <attr name="Logger\name.of.the.Logger" stringvalue="info"/>
        ...
    </fileobject>
    <!-- OR -->
    <fileobject name="Logger">
	<attr name="name.of.the.Logger" stringvalue="info"/>
        ...
    </fileobject>
</attributes>
```
This files is not as simple as the `logger.properties` file and silently ignores loggers names that were not previously configured within the layer.xml. This behavior is very confusing and error prone, therefore, `.attrs` is not recommended.

## How to debug logger configuration

The Useful-Toys _Platform_ module prints following INFO log messages on the root logger at startup. It conveniently informs which configuration files are been used and which level was applied to each logger.
```
INFO: Logger configuration: set all handlers to level ALL.
INFO: Logger configuration: load layer.xml file object nbfs://nbhost/SystemFileSystem/Logger at C:\Users\...\config\Logger
INFO: Logger configuration: load logger.properties file nbfs://nbhost/SystemFileSystem/logger.properties at C:\Users\...\config\logger.properties
INFO: Logger configuration: reinitialize LogManager.
INFO: Logger configuration: =INFO
INFO: Logger configuration: org.netbeans.log.startup=OFF
INFO: Logger configuration: org.usefultoys.netbeansrcp.platform.logger.example=INFO
```