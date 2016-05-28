# Eclipse project setup (work in progress)

## Pre Requirements:
* Eclipse IDE (tested on Eclipse Mars.2 )
* Java 8
* WildFly server  min. 8.2.0 Final ( http://wildfly.org/downloads/ )
* Lombok plugin ( https://projectlombok.org/download.html )
* Chrome with Selenium drivers (for Selenium tests)
* Postgresql (configurated with mrozadb)


## Steps to run Mroza show:
### Import project from GIT
* From navigation bar choose: File/Import.../
* From source list choose Maven/Check out Maven Projects from SCM
* In SCM URL, choose git as source and insert link for git repository (https://github.com/autyzm-pg/mroza.git)
* Finish import process

**Result**: mroza-show-* projects visible in project explorer

**Possible problems**: missing git scm -> install git scm connector from eclipse market

### Add WildFly server to Eclipse
* In Java EE perspective choose "Servers" view
* Click on link ("...create a new server")
* From list of servers choose "JBoss Community"/WildFly"(with version of installed server)
* Don't change default Server Adapter Settings
* On page "JBoss Runtime" choose directory of Wildfly server
* On page "add and remove" you can add mroza-ear-show to server
* You can start server by rightClick on Wildfly server and clicking start

**Result**: wildFly server is visible in servers view

### Selenium tests configuration
* create selenium configuration file (selenium_config.properties) in directory test/resources (mroza-show-web project)
* insert key: chrome-web-driver-path path_to_driver

### Update application.xml in mroza-show-ear (required for successfully running Selenium tests)
* in file application.xml is in "target" directory replace:

 `<context-root>mroza-show-web</context-root>` with `<context-root>/web</context-root>`

 and

 `<context-root>mroza-show-ws</context-root>` with `<context-root>/ws</context-root>`

* to update ear file, run "mvn package" in mroza-show-ear project

### Run unit tests
* If everything went well, unit tests should pass without problems.