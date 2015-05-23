There are two non-exclusive ways to configure the framework:

- by command line arg, aka system property, e.g. `mvn test -Dtinafw.browsers=chrome`
- by config files (`config.default.properties`, `config.custom.properties`)

A system property takes precedence over what is specified in the config files.

For more info, please see [Config](https://github.com/alb-i986/selenium-tinafw/blob/master/src/main/java/me/alb_i986/selenium/tinafw/config/Config.java).
