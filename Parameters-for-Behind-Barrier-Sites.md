Behind-barrier sites are those that require access credentials in order to access the Documents of interest. Such sites are a challenge to the automated crawling process, but custom BL modifications of the Heritrix software do support these kinds of site. However, additional information about the site in question is required.

In addition to the Target URL itself, the crawler needs to know which links to visit in order to login (where it can submit authentication credentials) and logout again when the crawl is completed. And of course the login credentials, obtained by the curator from the publisher, are also required.

Finding the Login and Logout URLs is often a matter of visiting the site in question and looking for the associated links on the web pages in question. If you find a link labelled “Login”, you can often right-click on the link (or button) and select “Copy Link Location” for the contextual drop-down menu. The same applies to the “Logout” button, which will likely only be visible after you have logged in to a site.

Several examples of this process are given in the following table:

|                     |                                                    |
|---------------------|----------------------------------------------------|
| Behind Barrier Site | https://mde.managers.org.uk                        |
| Login URL           | https://mde.managers.org.uk/login.aspx             |
| Logout URL          | https://mde.managers.org.uk/members/logout.aspx    |
|                     |                                                    |
| Behind Barrier Site | http://www.theworkfoundation.com                   |
| Login URL           | http://www.theworkfoundation.com/Login             |
| Logout URL          | http://www.theworkfoundation.com/login?logout=true |
|                     |                                                    |
| Behind Barrier Site |                                                    |
| Login URL           |                                                    |
| Logout URL          |                                                    |

Special care should be taken in order to not confuse the seed and login domains. For example, the site mde.managers.org.uk noted above also has a URL at [www.managers.org.uk](http://www.managers.org.uk), with an associated login page. But this page will not lead the crawler to any PDFs that can be associated with the mde.managers.org.uk domain.

The user is cautioned not to mix protocols when defining these URLs, which is to say, all URLs for a given Target should start with either http:// or https:// (but not a mixture of both).