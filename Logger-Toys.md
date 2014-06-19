# Logger Configuration

Turning logger on/off in Netbeans RCP applications is very cumbersome, as the Netbeans Platform fails to provide mechanisms for easy logger level configuration.

As described in the article [Logging in NetBeans](http://bits.netbeans.org/dev/javadoc/org-openide-util/org/openide/util/doc-files/logging.html), one may use:

* One command line argument for each logger as `-J-Dname.of.the.Logger.level=100`, defined within the /etc/netbeans.conf properties file of your application. For several loggers, your command line grows 
* Programmatic configuration of each logger as `System.setProperty("name.of.the.Logger.level", "100");`

Both alternatives don't allows users to change logger level by themselves.

## How to use

### Configuration through layer.xml

Add a string value property for each logger. The attribute name matches the logger name. The attribute string value matches one of the values of [Level](http://docs.oracle.com/javase/7/docs/api/java/util/logging/Level.html)

Example:
```
<filesystem>
    <folder name="Logger">
        <file name="Level">
            <attr name="name.of.the.Logger" stringvalue="fine" />
            ...
        </file>
    </folder>
</filesystem>
```

### Configuration on local user directory

```
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE attributes PUBLIC "-//NetBeans//DTD DefaultAttributes 1.0//EN" "http://www.netbeans.org/dtds/attributes-1_0.dtd">
<attributes version="1.0">
    <fileobject name="Level">
        <attr name="a" stringvalue="c"/>
        <attr name="b" intvalue="2"/>
        <attr name="c" boolvalue="true"/>
    </fileobject>
</attributes>
```
