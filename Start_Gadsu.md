
# Command Line Arguments

```
usage: gadsu
 -?,--help                Print this usage help.
 -a,--action <arg>        Add a custom action and quit (for debugging purpose).
 -d,--databaseUrl <arg>   Override JDBC URL to e.g.: 'jdbc:hsqldb:mem:mymemdb' (default is:
                          'jdbc:hsqldb:file:/Users/wu/.gadsu_dev/database/database').
 -p,--preferences <arg>   Change the default Java class to be used for preferences node.
 -x,--debug               Increase log level and register additional console appender.
```

## Start Actions

```
Available actions:
  --action=help ... prints this help
  --action="clearPrefs"... reset preferences to factory default
  --action="repairDb"... invoke FlyWay's repair method (useful on migrating problems)
```

It is theoretically possible to even pass arguments to actions (not used yet) via: `--action="myCommand;paramName1=paramValue1,paramName2=paramValue2"`