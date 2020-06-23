## Web Service (WebHook)

## Overview
* CxFlow listens to HTTP/S requests matching specific payloads that represent Pull/Merge Requests and Push Requests.
* > Bitbucket (Server & Cloud)
* > GitHub 
* > Azure DevOps / TFS
* > GitLab
* CxFlow is configured to process events associated with branches considered important/protected across the enterprise based on the following:
* > List of static values
* > > master
* > > develop
* > > release
> * List of regular expressions
> * External Groovy Script execution hooks
