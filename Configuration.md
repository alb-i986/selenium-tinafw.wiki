There are two non-exclusive ways to configure the framework:

- by command line arg, aka system property, e.g. `mvn test -Dtinafw.browsers=chrome`
- by config files (`config.default.properties`, `config.custom.properties`)

A system property takes precedence over what is specified in the config files.

For more info, please see the javadoc of [Config](http://alb-i986.github.io/selenium-tinafw/javadoc/me/alb_i986/selenium/tinafw/config/Config.html).