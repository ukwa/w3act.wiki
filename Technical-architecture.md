
* [Introduction](#wiki-introduction)
* [Data Sources](#wiki-data-sources)

## Introduction ##

As part of the [user workflows](User Flows), w3act links to or calls out to a number of existing APIs. It also acts as a data source for other systems, most notably, the web crawlers themselves. This page provides an overview of the high-level technical architecture, in terms of system integration.


## Data Sources ##

Here, we cover the data that w3act consumes or provides, as illustrated below.

![Integration Architecture](https://raw.github.com/wiki/ukwa/w3act/flows/IntegrationArch.png)

### ACT Prototype Legacy Data ###
The Drupal-based ACT Prototype is the primary source of legacy data. w3act is built to pull the data from that system in order to populate the database. Once w3act can be deployed in production, it will replaced the ACT Prototype.

Targets, but also Instances.

### UKWA Nominations ###
To completely replace the existing Selection and Permissions Tool, w3act provides a RESTful API where nominations received from [the UKWA nominations form](http://www.webarchive.org.uk/ukwa/info/nominate) can be posted.

[API Details TBA, including example JSON and curl command]

### Crawl Feeds ###
The primary way w3act drives the crawl is via a set of crawl feeds that are used to drive the crawlers. Critically, these feeds must only contain Targets for which we have permission to crawl. Furthermore, to ensure material is stored appropriately, we need separate feeds for Legal Deposition and By Permission crawls.

[More API details here]

For Legal Deposit Targets

    /targets/export/ld/{frequency}

For By Permission Targets

    /targets/export/by/{frequency}

where frequency can also be 'all', and/or we supply a list of frequencies in machine readable format:

    /targets/export/frequencies



### New Instance API ###
At the end of a successful crawl, the crawl system will attempt to inform w3act that there is a new instance of a given target available.

[API Details TBA, including example JSON and curl command]


### QA Wayback ###
As data is collected via our various crawls, snapshots of individual sites and resources become available via our internal Wayback service before they appear anywhere else. This QA Wayback service is a critical integration point for w3act, as the Wayback system helps w3act to provide the user with the information they need in order to populate the Instances of the Target sites from the domain crawls.

The Target page in w3act should also allow the user to see what copies are available, and promote them to Instances.

...[TBC]... Including Wayback XML API details, e.g. http://www.webarchive.org.uk/wayback/archive/xmlquery.jsp?url=http://www.google.co.uk see http://wwwoh-access.archive.org/wwwoh/waybackapi.htm

### UKWA Wayback ###
Similar to the integration with the QA Wayback, the w3act interface should check what snapshots are available via the public Wayback interface. It should highlight those that have been promoted for publishing, but are not available (yet), and highlight those that are public but are unknown to w3act or known but not marked for publishing.

## Mementos ##
For any given Target, the w3act interface should provide a link to the Mementos search interface for that item, e.g.

    http://www.webarchive.org.uk/mementos/search/http://example.com

