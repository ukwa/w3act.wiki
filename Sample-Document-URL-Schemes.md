The “Document URL Scheme” serves as a filter that ensures that unwanted PDFs are not included in the Watched Target crawl. The general rule for defining a Document URL Scheme is to start with the URL of an interesting Document, remove the leading or , and then trim the result string to the part that you expect to be common to all related PDFs.

Several examples of this process are given in the following table:

| Document URL                                                                                                                                         | Associated *Document URL Scheme*                                       |
|------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------|
| http://www.ofsted.gov.uk/sites/default/files/documents/surveys-and-good-practice/a/Are%20you%20ready%20Good%20practice%20in%20school%20readiness.pdf | **www.ofsted.gov.uk/sites/default/files**                              |
| http://www.ifs.org.uk/uploads/publications/comms/r96.pdf                                                                                             | **www.ifs.org.uk/uploads/publications/comms**                          |
| https://www.gov.uk/government/uploads/system/uploads/attachment\_data/file/325491/family-resources-survey-statistics-2012-2013.pdf                   | **www.gov.uk/government/uploads/system/uploads/attachment\_data/file** |
| http://bmdynamics.com/issue\_pdf/bmd110501-%2001-14.pdf                                                                                              | **bmdynamics.com/issue\_pdf**                                          |
| http://www.cipd.co.uk/binaries/labour-market-outlook\_2014-summer.pdf                                                                                | **www.cipd.co.uk/binaries**                                            |
