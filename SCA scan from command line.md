### CxFlow can initiate SCA scans with command line mode

There are 2 options to add SCA scan to the cli run:
* Add scanner argument to the cli command:  **--scanner=sca** 
* Add sca to the active vulnerabilities scanner in cxflow app.yml: 

![SCA CLI](https://user-images.githubusercontent.com/59255591/89220420-3232d380-d5da-11ea-9bce-9fd8a7b91d26.png)

### CxFlow can open security tickets upon SCA scan results 
in order to open SCA security tickets, set the bug tracker in cxflow app.yml file or in add the argument with your bug tracker type (for example: __--bug-tracker=Jira__)

 ### CxFlow can init git scan or upload zip folder to scan by sca:
 git scan:
 * -scan  --scanner=sca --app=MyApp --cx-project=test --repo-url=my-repo-url --repo-name=my-repo --branch=master --github  
 
 local zip scan:
 *  --scan --app=MyApp --cx-team="my-team" --cx-project="project" -- f="/Users/myProjects/project"
 
 