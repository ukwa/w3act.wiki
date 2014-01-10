These detailed installation instructions are intended for RHEL6.

## Pre-requisites
As outlined in the [README][1], w3act requires Java, Play, and by default a PostgreSQL database to connect to.

### Java
Our Java installation is manual and uses the Oracle jdk-7u45-linux-x64.tar.gz, which means that our 'java -version' is "build 1.7.0_45-b18". However, it is assumed that any Java v7 JDK is appropriate. This version should be the system default Java service.

Alternatively use following commands:

    # cd /home/ait/Downloads/
    # wget --no-cookies --no-check-certificate --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com%2F"    "http://download.oracle.com/otn-pub/java/jdk/7u45-b18/jdk-7u45-linux-x64.tar.gz"

Open java JDK archive:

    # tar xzf jdk-7u45-linux-x64.tar.gz\?AuthParam\=1389315645_23d791afdb9b9b12eac71a5702d01ed1 

Set up this java version as a main java version:

    # alternatives --install /usr/bin/java java /home/ait/Downloads/jdk1.7.0_45/bin/java 2
    # alternatives --config java
    # alternatives --install /usr/bin/java java /home/ait/Downloads/jdk1.7.0_45/bin/java 2
    # alternatives --config java

Check resultin java version:

    # java -version

### Play
Play is manually installed, using 'play-2.2.1.zip' from http://www.playframework.com/download. Note this play version is 2.2.1 and should be the system default Play service.

### Postgres
Our Postgres installation is internal, but principally:

    # yum install http://yum.postgresql.org/9.3/redhat/rhel-6-x86_64/pgdg-redhat93-9.3-1.noarch.rpm
    # yum install postgres93-server postgresql93-contrib
    # chkconfig postgresql-9.3 on

Postgres needs to be initialised:

    # service postgresql-9.3 initdb
    # service postgresql-9.3 start
- this should start Postgres on default port 5432

Postgres user authentication also needs to be amended. Change the 'local' and IPv4 'host' methods to 'password' within '(postgres installation directory)/pg_hba.conf'. Edit Postgres configuration files:

    # vim /var/lib/pgsql/9.3/data/postgresql.conf

add or enable following settings:

    listen_addresses = '*'          # what IP address(es) to listen on;
                                    # comma-separated list of addresses;
                                    # defaults to 'localhost'; use '*' for all
                                    # (change requires restart)
    port = 5432                     # (change requires restart)

    # vim /var/lib/pgsql/9.3/data/pg_hba.conf
    add or enable following settings:
    local   all             all                                     trust
    # IPv4 local connections:
    host    all             all             127.0.0.1/32            md5
    # IPv6 local connections:
    host    all             all             ::1/128                 md5

After editing service restart is required:

    # service postgresql-9.3 restart

Check if server is running on port 5432:

    # netstat -ant | grep 5432

Once Postgres is installed, the user 'training' should be created and then the 'w3actprod' database created, which user 'training' should be set as owner.
First, log into the newly created 'postgres' account:

    # su -l postgres
    $ createuser -P (as a password use e.g. 'training')
    $ createdb w3actprod
    $ psql w3actprod

Using psql program you can apply 'help' command. For exit use '\q' command.

    w3actprod=# CREATE USER training WITH SUPERUSER LOGIN PASSWORD 'training';
    $ exit

Install GUI for database handling:

    # yum install pgadmin3_93
    
After you've started this program use button "Add a connection to a server" in a left upper coner. 
Then fill input field for instance:

    Name:           w3actprod
    Host:           localhost
    Port:           5432
    MaintainanceDB: postgres
    Username:       training
    Password:       training

### Maxmind
There is an extra requirement for this w3act service, which is a Maxmind GeoIP2 database. However, this is pre-packaged in this repository and there is no further configuration required.

## Setting up a development instance

    # git clone https://github.com/ukwa/w3act.git
    # cd w3act
    # play run

## Setting up a test instance

    # git clone https://github.com/ukwa/w3act.git
    # cd w3act
    # play start

TODO Describe this a but more and check it is correct.

## Setting up a production instance
    # git clone https://github.com/ukwa/w3act.git
    # cd w3act
    # play clean stage

### Logging configuration

There are two possibilities. The first one is to configure the logging level using the logger key in your conf/application.conf file. Play defines a default application logger for your application, which is automatically used when you use the default Logger operations.

    # Root logger:
    logger=ERROR

    # Logger used by the framework:
    logger.play=INFO

    # Logger provided to your application:
    logger.application=DEBUG

Another possibility is to use logback configuration. The default configuration file (logger.xml) comes with play in the production mode and defines two appenders, one dispatched to the standard out stream, and the other to the logs/application.log file. If you want to fully customize logback, just create an alternative logback config file called e.g. prod-logger.xml and copy that to conf/ directory of your application. In this file you can specify your logging output e.g. production.log:

    # <appender name="FILE" class="ch.qos.logback.core.FileAppender">
    #     <file>/var/log/production.log</file>
    #     <encoder>
    #         <pattern>%date - [%level] - from %logger in %thread %n%message%n%xException%n</pattern>
    #     </encoder>
    # </appender>

Using "-Dlogger.file" property you can specify another logback configuration file to be loaded from the file system. E.g.

    # target/universal/stage/bin/w3actprod -Dconfig.file=conf/prod.conf -Dlogger.file=/home/ait/projects/w3act/conf/prod-logger.xml

### Create a binary distribution

    # git clone https://github.com/ukwa/w3act.git
    # cd w3act
    # ./cleanup.sh for Linux or cleanup.bat for Windows
Use play command if it is in path:
    # play clean stage
or directly from play installation:
    # /home/ait/Downloads/play-2.2.0/play clean stage

This creates the service start-up script within target/universal/stage/bin/w3act
Run created script for Linux:
   # target/universal/stage/bin/w3actprod -Dconfig.file=/home/ait/projects/w3act/conf/prod.conf 
or for Windows:
   # target/universal/stage/bin/w3actprod.bat 

TODO How to create a proper binary distribution, see [Production Configuration][4], [Production Distribution][2] and the [native packager][3]

### Deploy a binary distribution

TODO How to use the package created above.

[1]: https://github.com/ukwa/w3act/blob/master/README.md
[2]: http://www.playframework.com/documentation/2.2.x/ProductionDist
[3]: http://www.scala-sbt.org/sbt-native-packager/
[4]: http://www.playframework.com/documentation/2.2.x/ProductionConfiguration