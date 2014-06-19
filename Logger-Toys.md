* auto-gen TOC:
{:toc}

# Logger Configuration

Turning logger on/off in Netbeans RCP applications is very cumbersome, as the Netbeans Platform fails to provide mechanisms for easy logger level configuration.

As described in the article [Logging in NetBeans](http://bits.netbeans.org/dev/javadoc/org-openide-util/org/openide/util/doc-files/logging.html), one may use:

* One command line argument for each logger as `-J-Dname.of.the.Logger.level=100` within the /etc/netbeans.conf properties file of your application. 
* Programmatic configuration of each logger as `System.setProperty("name.of.the.Logger.level", "100");`

The first alternative joining all logger configuration into a single line, mixed with other unrelated configuration. It does not favor readability and organization. Further, numeric values are less intuitive than their respective known Level constants.
The second alternative requires recompiling the application, which is absolute out of question for an already deployed application. 

## How it works

The Logger-Configuration module provides an installer that reads logger configuration from other sources: layer.xml, netbeans preferences and property files from user configuration directory.

## How to use

Add the Logger-Toys suite to your application and ensure that the Logger-Configuration module is enabled. Your modules are not required do depend explicitly on Logger-Configuration.

### Configuration through module layer.xml

Modules may provide default logger level configuration on their layer.xml file. 

Each logger level is configured as an attribute of the `Logger` file object. The attribute name matches the logger name. The attribute value must be one of accepted by the [Level.parse(String)](http://docs.oracle.com/javase/7/docs/api/java/util/logging/Level.html#parse%28java.lang.String%29) method:
`OFF`, `SEVERE`, `WARNING`, `INFO`, `CONFIG`, `FINE`, `FINER`, `FINEST`, `ALL`.

Example:
```
<filesystem>
    <folder name="Logger">
        <attr name="name.of.the.Logger" stringvalue="fine" />
        ...
    </folder>
</filesystem>
```

### Configuration on local user directory

The logger levels may be overridden in the local application configuration directory.
This directory is typically found at: 
During debug sessions, this directory is `Application\build\testuserdir\config`.
This directory should contain a `.nbattrs` file with properties that override the default logger level configuration.
If the file does not exist, it will be created automatically for convenience on the first execution.

Configuration is quite similar to the `layer.xml` file. Each logger is configured as an attribute of the Logger file object. The attribute name matches the logger name. The attribute value must be one of accepted by the [Level.parse(String)](http://docs.oracle.com/javase/7/docs/api/java/util/logging/Level.html#parse%28java.lang.String%29) method:
OFF, SEVERE, WARNING, INFO, CONFIG, FINE, FINER, FINEST, ALL.

Example:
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
### Configuration through property file

The logger levels also may be overridden in a logger.property file within the local application configuration directory.
This logger.properties file is typically found at: 
During debug sessions, this file is `Application\build\testuserdir\config\Logger\logger.properties`.
If the file does not exist, it will be created automatically for convenience on the first execution.

Example:
```
name.of.the.Logger=info
```

# Logger-SLF4J-Libs

Netbeans relies only on standard Java infrastructure, which includes the cumbersome Java logging API. The SLF4J logging API has proven to provide simpler and more effective logging pattern.

## How it works

The Logger-SLF4J-Libs module wraps the well known SLF4J logging API.

## How to use

Add the Logger-Toys suite to your application and ensure that the Logger-SLF4J-Libs module is enabled. Your modules are required do depend on Logger-SLF4J-Libs.