# CxFlow Integration with SCA

|Feature Name |  Released Version | Cx-Flow Released Link |
|:---         | :---              | :---                  |
| <ul><li>Initiate new scan & parse results<br><li>GitHub Pull-Request scan summary<br><li>Jira Ticketing</ul> | 1.6.0 | https://github.com/checkmarx-ltd/cx-flow/releases/tag/1.6.0 |
| <ul><li>SCA Filtering<br><li>SCA ticketing<br>integration with Gitlab & Azure<ul> | 1.6.1 | https://github.com/checkmarx-ltd/cx-flow/releases/tag/1.6.1 |
| <ul><li>SCA Thresholds<br><li>SCA Config As Code<ul> | 1.6.2 | https://github.com/checkmarx-ltd/cx-flow/releases/tag/1.6.2 |
| <ul><li>SCA cli scans</li></ul> | 1.6.4 | https://github.com/checkmarx-ltd/cx-flow/releases/tag/1.6.4 |


With CxFlow you can trigger SCA scans based on webhook events

To see how to register CxFlow to webhook events please see this page: [Webhook Registration](https://checkmarx.atlassian.net/wiki/spaces/PTS/pages/1277722692/WebHook+Registration?atlOrigin=eyJpIjoiZGZmOTc5NmMxMDcyNDIzZTkwM2FhZDY1MmE3YjI0NWQiLCJwIjoiYyJ9)


**Add SCA configuration**

In order to choose your vulnerabilities scanner, add this property under the cx-flow section

**_enabled-vulnerability-scanners:_**  
 **_- sca_**  
 **_- sast_**  


![sca vulnerability scanner image](https://user-images.githubusercontent.com/59255591/89194488-1d414a80-d5b0-11ea-9de0-de671bc46056.png)


you can choose to trigger SAST scan, SCA scan or both **(in case none of the scanners is chosen or the enabled-vulnerability-scanner section is missing - the default would a SAST scan for backwards compatibility)**

In addition, add sca section with the following properties:  
**sca:**  
  - appUrl: https://sca.scacheckmarx.com  
  - apiUrl: https://api.scacheckmarx.com  
  - accessControlUrl: https://platform.checkmarx.net  
  - tenant: <your tenant name>  
  - username: <userxx>  
  - password: <pasxx>  


![1](https://user-images.githubusercontent.com/59255591/89195005-cdaf4e80-d5b0-11ea-9408-3d498f7d5c28.png)


