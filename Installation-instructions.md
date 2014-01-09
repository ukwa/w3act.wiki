These detailed installation instructions are intended for RHEL6.

## Pre-requisites
As outlined in the [README][1], w3act requires Java, Play, and by default a PostgreSQL database to connect to.

### Java
Our Java installation is manual and uses the Oracle jdk-7u45-linux-x64.tar.gz, which means that our 'java -version' is "build 1.7.0_45-b18". However, it is assumed that any Java v7 JDK is appropriate. This version should be the system default Java service.

### Play
Play is manually installed, using 'play-2.2.1.zip' from http://www.playframework.com/download. Note this play version is 2.2.1 and should be the system default Play service.

### Postgres
Our Postgres installation is internal, but principally:

    # yum install http://yum.postgresql.org/9.3/redhat/rhel-6-x86_64/pgdg-redhat93-9.3-1.noarch.rpm
    # yum install postgres93-server
    # chkconfig postgresql-9.3 on

Postgres needs to be initialised:

    # service postgresql-9.3 initdb
    # service postgresql-9.3 start
- this should start Postgres on default port 5432

Once Postgres is installed, the user 'training' should be created and then the 'w3actprod' database created, which user 'training' should be set as owner.
First, log into the newly created 'postgres' account:

    # su - postgres
    $ createuser --createdb --pwprompt training
    $ createdb w3actprod --owner=training
    $ exit

Postgres user authentication also needs to be amended. Change the 'local' and IPv4 'host' methods to 'password' within '(postgres installation directory)/pg_hba.conf'

### Maxmind
There is an extra requirement for this w3act service, which is a Maxmind GeoIP2 database. However, this is pre-packaged in this repository and there is no further configuration required.

## Setting up a development instance

    # git clone --recursive git@github.com:ukwa/w3act.git
    # cd w3act
    # play run

## Setting up a test instance

    # git clone --recursive git@github.com:ukwa/w3act.git
    # cd w3act
    # play start
    ^D

TODO Describe this a but more and check it is correct.

## Setting up a production instance

### Create a binary distribution

    # git clone --recursive git@github.com:ukwa/w3act.git
    # cd w3act
    # play clean stage

This creates the service start-up script within target/universal/stage/bin/w3act

TODO How to create a proper binary distribution, see [Production Configuration][4], [Production Distribution][2] and the [native packager][3]

### Deploy a binary distribution

TODO How to use the package created above.

[1]: https://github.com/ukwa/w3act/blob/master/README.md
[2]: http://www.playframework.com/documentation/2.2.x/ProductionDist
[3]: http://www.scala-sbt.org/sbt-native-packager/
[4]: http://www.playframework.com/documentation/2.2.x/ProductionConfiguration