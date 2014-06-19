# Logger Configuration

Turning logger on/off in Netbeans RCP applications is very cumbersome, as the Netbeans Platform fails to provide mechanisms for easy logger level configuration.

As described in the article [Logging in NetBeans](http://bits.netbeans.org/dev/javadoc/org-openide-util/org/openide/util/doc-files/logging.html), one may use:

* One command line argument for each logger as `-J-Dname.of.the.Logger.level=100`, defined within the /etc/netbeans.conf properties file of your application. For several loggers, your command line grows 
* Programmatic configuration of each logger as `System.setProperty("name.of.the.Logger.level", "100");`

Both alternatives don't allows users to change logger level by themselves.

## How to use

### Configuration through layer.xml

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

