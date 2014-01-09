This detailed installation instructions are intended for RHEL/CentOS.

## Pre-requisites
As outlined in the [README][1], w3act requires Play, Java, and by default requires a PostgreSQL database to connect to.

    yum install play java postgres < WHAT ACTUALLY HAPPENS HERE?
    pgsql create use and DB with usual pw < WHAT ACTUALLY HAPPENS HERE?

TODO Fill out the actualy command used.
TODO Maxmind GeoIP2 is pre-packaged in the repo, right?

## Setting up a development instance

    $ git clone --recursive git@github.com:ukwa/w3act.git
    $ cd w3act
    $ play run

TODO Check this is correct.

## Setting up a test instance

    $ git clone --recursive git@github.com:ukwa/w3act.git
    $ cd w3act
    $ play start
    ^D

TODO Describe this a but more and check it is correct.

## Setting up a production instance

### Create a binary distribution

    $ git clone --recursive git@github.com:ukwa/w3act.git
    $ cd w3act

TODO How to create a proper binary distribution, see [Production Configuration][4], [Production Distribution][2] and the [native packager][3]

### Deploy a binary distribution

TODO How to use the package created above.

[1]: https://github.com/ukwa/w3act/blob/master/README.md
[2]: http://www.playframework.com/documentation/2.2.x/ProductionDist
[3]: http://www.scala-sbt.org/sbt-native-packager/
[4]: http://www.playframework.com/documentation/2.2.x/ProductionConfiguration