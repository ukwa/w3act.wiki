To start developing W3ACT, you need to set up a local development environment. First, you need access to the code:

* Set up a GitHub account
* Ask for access to the https://github.com/ukwa/w3act repository (or make your own fork)
* Clone the repository locally

## Using the Play Framework

W3ACT uses Play version 2.2.x, and you'll need to set up a local installation along with Oracle Java 7. If you've not used the Play Framework before, you can follow the 'Getting Started' section of  the [Play 2.2.x manual](https://www.playframework.com/documentation/2.2.x/Home)

Once you're comfortable with invoking the ```play``` application, you should be able to start to run W3ACT locally.  

    play run

Currently, this also requires a local PostgreSQL database, but you can create a new configuration file and use the H2 in-memory DB instead.

At this point, you should be able to make minor bug changes and test them locally.

## Understanding the W3ACT codebase

You can look at the [README](https://github.com/ukwa/w3act#w3act) and the [wiki](https://github.com/ukwa/w3act/wiki). However, some of the documentation is out of date, so please get in touch if the information you are seeing does not make sense. 