# SCA Thresholds

**Feature Description** 

Cx-Flow supports 2 kind of thresholds: 
* Severity  Thresholds (count per severity): 
* Score Threshold 

When performing a scan, if at least one of the thresholds is violated, Cx-Flow will fail the pull request and it will be marked as failed. 

**Feature SCM Supportability**

The thresholds feature is supported in the following source-code managements: 
* ADO 
* GitHub 
* BitBucket  

Thresholds are configured in the application.yml within the sca section:

![sca Thresholds config](https://user-images.githubusercontent.com/59255591/89210018-07d81a80-d5c8-11ea-9cd8-8fcb28b2f354.png)

**On the supported SCM sections: (e.g. GitHub section)**   
  1.Define the block-merge with true value  
  2.Define the error-merge with true value
  
**Threshold configuration – General**   
Cx-Flow uses the thresholds to ease its (no) tolerance of findings.  
* Severity – this threshold tells Cx-Flow what is the maximum number of findings (per severity) allowed, before failing the pull request. 
* Score – this threshold tells Cx-Flow what is the maximum acceptable score (of all findings), before failing the pull request. 

Note:  
* if only one threshold type is defined, the other one will be ignored 
* that the thresholds are on findings and not on issues. 
* if no threshold is defined, cx-flow will fail the pull request if there is any finding. 
* thresholds are checked after the execution of filters. 

**An example for pull request failure:** 

![sca block merge](https://user-images.githubusercontent.com/59255591/89210387-b1b7a700-d5c8-11ea-9230-c77d2115df29.png)

