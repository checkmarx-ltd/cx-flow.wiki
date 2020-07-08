* Monitoring
* Encryption
* External Scripting
* Main (Global) Properties
* Configuration Definitions
> * 9.0 Configuration Changes
> * Filtering
> * Break build
* WebHook Configuration
> * WebHook URL Parameters - Code
> * WebHook URL Override Parameters - Details (related to above)
* Repository configuration blocks
> * GitHub
> * GitLab
> * Azure DevOps
> * Bitbucket (Cloud and Server)
* JSON Config Override
* BugTrackers

CxFlow uses **SpringBoot** and requires using an **application.yml** file to drive the execution. The sections below outlines available properties and when/how they can be used in different execution modes.  In addition, all the SpringBoot configuration rules apply. For additional information on SpringBoot, refer to 
https://docs.spring.io/spring-boot/docs/current/reference/html/boot-features-external-config.html

To allow for bootstrapping the launch process with various configurations, especially with containers, CxFlows uses overrides on the command line using the `--propery.name=Value` format as well as `PROPERTY_NAME` environment variable overrides.

All the relevant configuration is defined by the **application.yml** file that resides in the same directory as the jar file, or if an explicit configuration override is provided on the command line as follows:

`java -jar cx-flow-<ver>.jar --spring.config.location=/path/to/application.yml`

## Monitoring
CxFlow has Actuator built in and enabled for monitoring purposes:
https://docs.spring.io/spring-boot/docs/2.2.0.M2/reference/html/production-ready-features.html

## Encryption
CxFlow is bundled with support for Jasypt for encrypting property files:
http://www.jasypt.org/

Sample:
https://www.ricston.com/blog/encrypting-properties-in-spring-boot-with-jasypt-spring-boot/

To avoid storing the decryption password in the YAML configuration, invoke CxFlow with the password and the encryption algorithm specified on the command line:

`java -jar cx-flow-<ver>.jar --jasypt.encryptor.password=passphrase --jasypt.encryptor.algorithm=PBEWITHHMACSHA512ANDAES_256`

If desired, the password can also be specified in the YAML configuration file:
`jasypt:`
> `encryptor:`
> > `password: passphrase`
> > `algorithm: PBEWITHHMACSHA512ANDAES_256`

**NOTE: Choose the algorithm appropriate for your deployment. This is a sample.
Environment variables can be leveraged for injecting the required jasypt cli values specified above:**

`JASYPT_ENCRYPTOR.PASSWORD=passphrase`

`JASYPT_ENCRYPTOR.ALGORITHM=PBEWITHHMACSHA512ANDAES_256`

To create encrypted text, use the following command line to produce a base-64 encoded string:

`java -cp <cx-flow.jar> -Dloader.main=org.jasypt.intf.cli.JasyptPBEStringEncryptionCLI  org.springframework.boot.loader.PropertiesLauncher ivGeneratorClassName=org.jasypt.iv.RandomIvGenerator input="stuff to encrypt goes here" password=passphrase algorithm=PBEWITHHMACSHA512ANDAES_256`

Encrypted values can be assigned to fields in the YAML configuration file using the format **ENC(<base-64 encoded ciphertext>)**.  Example:

`jira:`
> `token: ENC(r2Q0H31voNvp4NWHQ3bSkNzxmguHnHe/fuA+JiJ6DeOt8Fbzcslm6Hlly78dm6RONSaL8lGywG5atPC0xzyCsA==)`

## External Scripting
There are places where a custom **groovy** script can be used while executing CxFlow.  These include:
* Deciding which branch is applicable for scanning (Sample script attached to this page)
* The project name to be used
* The team to be used
For additional information, refer to the configuration options below.

## Main (Globl) Properties

### Application Properties Sample

`server:`

> `port: ${PORT:8080}`

 
`logging:`

> `file: flow.log`


`cx-flow:`

> `contact: admin@cx.com`

> `bug-tracker: Json`

> `bug-tracker-impl:`

> > `- CxXml`

> > `- Csv`

> > `- Json`

> > `- GitLab`

> > `- GitHub`

> > `- Azure`

> > `- Rally`

> `branches:`

> > `- develop`

> > `- master`

> > `- release`-\w+ # regular expressions supported. If branch-script is provided, this is ignored. branch-script: D:\\tmp\Branch.groovy #default empty/not used`

> `filter-severity:`

> > `- High`

> `filter-category:`

> > `- Stored_XSS`

> > `- SQL_Injection`

> `filter-cwe:`

> > `- 89`

> > `- 79`

> `filter-status:`

> > `- New`

> > `- Confirmed`

> `mitre-url: https://cwe.mitre.org/data/definitions/%s.html`

> `wiki-url: https://checkmarx.atlassian.net/wiki/spaces/AS/pages/79462432/Remediation+Guidance`

> `codebash-url: https://cxa.codebashing.com/courses/`

> `track-application-only: false`

> `web-hook-queue: 20`

> `scan-result-queue: 8`

> `break-build: false`

> `scan-resubmit: false`

> `http-connection-timeout: xxx #milliseconds - default 30000`

> `http-read-timeout: xxx #milliseconds - default 120000`


> `mail:`

> > `host: smtp.gmail.com`

> > `port: 587`

> > `username: xxx`

> > `password: xxx`

> > `enabled: true`


`checkmarx:`

> `username: xxx`

> `password: xxx`

> `client-secret: xxx`

> `base-url: https://cx.aws.checkmarx.com`

> `multi-tenant: true`

> `scan-preset: Checkmarx Default`

> `configuration: Default Configuration`

> `team: \CxServer\SP\Machina`

> `scan-timeout: 120 #Webhook and --scan command line only, number of minutes`

> `jira-project-field: jira-project`

> `jira-issuetype-field: jira-issuetype`

> `jira-custom-field: jira-fields`

> `jira-assignee-field: jira-assignee`

> `preserve-xml: true`

> `url: ${checkmarx.base-url}/cxrestapi`

`#WSDL Config`

> `portal-url: ${checkmarx.base-url}/cxwebinterface/Portal/CxWebService.asmx`

> `sdk-url: ${checkmarx.base-url}/cxwebinterface/SDK/CxSDKWebService.asmx`

> `portal-wsdl: ${checkmarx.base-url}/Portal/CxWebService.asmx?wsdl`

> `sdk-wsdl: ${checkmarx.base-url}/SDK/CxSDKWebService.asmx?wsdl`

> `project-script: D:\\tmp\CxProject.groovy #default empty/not used`

> `team-script: D:\\tmp\CxTeam.groovy #default empty/not used`

 
`github:`

> `webhook-token: XXXXX`

> `token: XXXXX`

> `url: https://github.com`

> `api-url: https://api.github.com/repos/`

> `false-positive-label: false-positive`

> `block-merge: true`

> `cx-summary-header: Checkmarx Scan Summary`

> `cx-summary: true #default false if not provided`

> `flow-summary-header: Violation Summary`

> `flow-summary: true #default true if not provided`

> `detailed-header: Details`

> `detailed: true #default true if not provided`

 
`gitlab:`

> `webhook-token: XXXXX`

> `token: XXXXX`

> `url: https://gitlab.com`

> `api-url: https://gitlab.com/api/v4/`

> `false-positive-label: false-positive`

> `block-merge: true`

 
`bitbucket:`

> `webhook-token: XXXXX`

> `token: XXXXX`

> `url: https://api.bitbucket.org`

> `api-path: /2.0`

> `false-positive-label: false-positive`

 
`azure:`

> `webhook-token: xxxx`

> `token: xxxx`

> `url: https://dev.azure.com`

> `issue-type: issue`

> `api-version: 5.0`

> `false-positive-label: false-positive`

> `#block-merge: true`

 
`rally:`

> `token: xxxx`

> `rally-project-id: xxxx`

> `rally-workspace-id: xxxx`

> `url: https://rallydev.com`

> `api-url: https://rally1.rallydev.com/slm/webservice/v2.0`

 
`jira:`

> `url: https://xxxx.atlassian.net`

> `username: XXXXX`

> `token: XXXXX`

> `project: <JIRA PROJECT>`

> `issue-type: <JIRA ISSUE TYPE>`

> `priorities:`

> > `Critical: Highest`

> > `High: High`

> > `Medium: Medium`

> > `Low: Low`

> > `informational: Lowest`

> `open-transition: In Review`

> `close-transition: Done`

> `open-status:`

> > `- To Do`

> > `- In Progress`

> > `- In Review`

> `closed-status:`

> > `- Done`

> `fields:`

> > `- type: result`

> > > `name: application`

> > > `jira-field-name: Application`

> > > `jira-field-type: label`

> > `- type: result`

> > > `name: cve`

> > > `jira-field-name: CVEs`

> > > `jira-field-type: label`

> > `- type: result`

> > > `name: cwe`

> > > `jira-field-name: CWEs`

> > > `jira-field-type: label`

> > `- type: result`

> > > `name: category`

> > > `jira-field-name: Category`

> > > `jira-field-type: label`

> > `- type: result`

> > > `name: loc`

> > > `jira-field-name: LOC`

> > > `jira-field-type: label`

> > > `jira-default-value: XXXXX`
 

`json:`

> `file-name-format: "[NAMESPACE]-[REPO]-[BRANCH]-[TIME].json"`

> `data-folder: "C:\\tmp"`

 
`cx-xml:`

> `file-name-format: "[NAMESPACE]-[REPO]-[BRANCH]-[TIME].xml"`

> `data-folder: "C:\\tmp"`

 
`csv:`

> `file-name-format: "[TEAM]-[PROJECT]-[TIME].csv"`

> `data-folder: "C:\\tmp"`

> `include-header: true`

> `fields:`

> > `- header: Customer field (Application)`

> > > `name: application`

> > > `default-value: unknown`

> > `- header: Primary URL`

> > > `name: static`

> > > `default-value: ${tmp.url}`

> > `- header: severity`

> > > `name: severity`

> > `- header: Vulnerability ID`

> > > `name: summary`

> > > `prefix: "[APP]:"`

> > `- header: file`

> > > `name: filename`

> > `- header: Vulnerability ID`

> > > `name: summary`

> > `- header: Vulnerability Name`

> > > `name: category`

> > `- header: Category ID`

> > > `name: cwe`

> > `- header: Description`

> > > `name: summary`

> > > `prefix: "*"`

> > > `postfix: "*"`

> > `- header: Severity`

> > > `name: severity`
> `- header: recommendation`

> > > `name: recommendation`

## Configuration Definitions
Refer to the sample configuration above for the entire yaml structure.

| Config      | Default | Required | WebHook | Command Line | Notes                                                                    |
|-------------|---------|----------|---------|--------------|--------------------------------------------------------------------------|
| **server**  |         |          |         |              |                                                                          |
| port        | 8080    | No       | Yes     | No           | The default value is 8080 unless an environment variable port is defined |
| **cx-flow** |         |          |         |              |                                                                          |
| contact     |         | No       |         |              | Contact email for the CxFlow administrator                               |
| bug-tracker |         | Yes      | Yes     | Yes          | Must be one of the following:                                            |
|             |         |          |         |              | None                                                                     |
|             |         |          |         |              | Jira                                                                     |
|             |         |          |         |              | Email                                                                     |
|             |         |          |         |              | Any value specified in the bug-tracker-impl custom bean implementations list (a white list of bug tracker implementations) |
|             |         |          |         |              | **Note**:  JIRA/EMAIL/NONE are built in and not required in the bug-tracker-impl list |
| bug-tracker-impl |    | No (Only if using one of the applicable bug tracker implementations | Yes | Yes | List of available bug trackers (feedback channels).  Currently support for: |
|             |         |          |         |              | Csv |
|             |         |          |         |              | Json |
|             |         |          |         |              | CxXML |
|             |         |          |         |              | GitLab |
|             |         |          |         |              | GitHub |
|             |         |          |         |              | Azure |
|             |         |          |         |              | Rally |
| branches    |         | No       | Yes     | No           | List of protected branches that drive scanning within the WebHook flow.  If a pull or push event is initiated to one of the protected branches listed here, the scan is initiated.  For example |
|             |         |          |         |              | develop |
|             |         |          |         |              | master |
|             |         |          |         |              | security |
|             |         |          |         |              | release-\w+ |
|             |         |          |         |              | If no value is provided, all branches are applicable |
|             |         |          |         |              | Regular expressions are supported. (i.e. release-\w+ will match any branches starting with release-) |
| branch-script |       | No       | Yes     | No           | A **groovy** script that can be used to decide, if a branch is applicable for scanning. This applies to any client custom lookups and other integrations.  The script is passed as a **"request"** object of the type **com.checkmarx.flow.dto.ScanRequest** and must return **boolean** (true/false). If this script is provided, it is used for all decisions associated with determining applicability for a branch event to be scanned. **A sample script is attached to this page. |
| filter-severity |     | No       | Yes    | Yes           | The severity can be filtered during feedback (**High**, **Medium**, **Low**, **Informational**).  If no value is provided, all severity levels are applicable. |
| filter-category |     | No       | Yes    | Yes           | The list of vulnerability types to be included with the results (**Stored_XSS**, **SQL_Injection**) as defined within Checkmarx.  If no value is provided, all categories are applicable. |
| filter-cwe      |     | No       | Yes    | Yes           | The list of CWEs to be included with the results (**79**, **89**).  If no value is provided, all categories are applicable. |
| filter-status   |     | No       | Yes    | Yes           | The available options are **Urgent** and **Confirmed**.  This only allows for filtering the results that have been confirmed/validated within Checkmarx. |
| mitre-url       |     | No       | Yes    | Yes           | Provides a link in the issue body for **Jira**, **GitLab Issues** and **GitHub Issues** to help guide developers.  The link is not provided, if left empty or omitted. |
| wiki-url        |     | No       | Yes    | Yes           | Provides a link in the issue body for **Jira**, **GitLab Issues** and **GitHub Issues** associated with internal program references (program/assessment methodology, remediation guidance, etc).  The link is not provided, if left empty or omitted. |
| codebash-url    |     | No       | Yes    | Yes           | Provides a link in the issue body for **Jira**, **GitLab Issues** and **GitHub Issues**  associated with training. The link is titled **'Training'** and is not provided, if left empty or omitted. |
| track-application-only | false | No* | Yes | Yes          |                                                                        |
| web-hook-queue         | 100   | No* | Yes | No           | The maximum number of active scans initiated via WebHook at a given time.  Requests remain queued until a slot is free. |
| scan-result-queue      | 4     | No* | Yes | Yes          | The maximum number of scan results being processed at the same time.  Requests remain queued until a slot is free.  As XML files can become large, it is important to limit the number that can be processed at the same time. |
| break-build            | false | No* | No  | Yes          | A non-zero return code (10) is provide when any of the filtering criteria is met within scan results. |
| http-connection-timeout | 30000 | No* | Yes | Yes         | Http client connection timeout setting.  Not applied for the Jira client. |
| http-read-timeout | 120000      | No* | Yes | Yes         | Http client read timeout setting.  Not applied for the Jira client. |
| mail              | enabled:false | No* | Yes | Yes       | SMTP configuration - host, port, username, password, enabled (false by default).  When enabled, email is a valid feedback channel, and an html template is used to provide result details. During WebHook execution, the email is sent to the list of committers in the push event.
| auto-profile      | false         | No  | Yes | No        | During WebHook execution, language stats and files are gathered to help determine an appropriate preset to use.  By default, the profiling initially occurs only when a project is new/created for the first time.  Refer to [CxFlow Automated Code](https://checkmarx.atlassian.net/wiki/spaces/PTS/pages/1345586126/CxFlow+Automated+Code+Profiling) Profiling for details.
| always-profile    | false         | No  | Yes | No        | This enforces the auto-profile execution for each scan request regardless of whether the project is new or not. |
| profiling-depth   | 1             | No  | Yes | No        | The folder depth that is inspected for file names during the profiling process, which means looking for specific file references, i.e. web.xml/Web.config |
| profile-config    | CxProfile.json | No | Yes | No        | The file that contains the profile configuration mapping. |
| scan-resubmit     | false          | No | Yes | Yes       | When **True**: If a scan is active for the same project, CxFlow cancels the active scan and submits a new scan. When **False**: If a scan is active for the same project, CxFlow does not submit a new scan. |
| **checkmarx**     |                |    |     |           |                                                                           |
| username          |                | Yes | Yes | Yes      | Service account for Checkmarx                                             |
| password          |                | Yes | Yes | Yes      | Service account password Checkmarx                                        |
| client-secret     |                | Yes | Yes | Yes      | OIDC client secret for API login to Checkmarx                             |
| base-url          |                | Yes | Yes | Yes      | Base FQDN and port for Checkmarx                                          |
| multi-tenant      | false          | No* | Yes | Yes (Scan only) | If yes, the name space is created or reused, if it has been pre-registered or already created for previous scans)    |
| scan-preset       | Checkmarx Default | No* | Yes | Yes (Scan only) | The default preset used for the triggered scan                 |
| configuration      | Default Configuration | No* | Yes | Yes (Scan only) | Checkmarx scan configuration setting |
| team          |                | Yes (not for XML parse mode) | Yes | Yes (Scan only)  | Base team in Checkmarx to drive scanning and retrieving of results |
| scan-timeout       | 120 | No* | Yes | Yes (scan only) | The amount of time (in minutes) that CxFlow will wait for a scan to complete to process the results.  The Checkmarx scan remains as is, but no feedback is provided |
| jira-project-field | jira-project | No | Yes | Yes | Custom Checkmarx field name to override Jira Project setting for a given Checkmarx scan result / project |
| jira-issuetype-field | jira-issuetype | No | Yes | Yes | Custom Checkmarx field name to override Jira Issue Type settings for a given Checkmarx scan result / project |
| jira-custom-field | jira-fields | No | Yes | Yes | Custom Checkmarx field name to override Jira custom field mappings for a given Checkmarx scan result / project |
| jira-assignee-field | jira-assignee | No | Yes | Yes | Custom Checkmarx field name to override Jira assignees for a given Checkmarx scan result / project |
| preserve-xml | false | No* | Yes | Yes | This flag is used to preserve the original XML results retrieved by the Checkmarx scan inside the ScanResults object to be later used by a Custom bug tracker implementation, if required.  Currently, **CxXMLIssueTracker** uses this flag |
| incremental | false | No* | Yes| Yes | Enables support for incremental scan support when CxFlow is triggering scans.  The incremental-num-scans and incremental-threshold values must not be exceeded for the last available full scan criteria. |
| incremental-num-scans | 5 | No* | Yes | Yes (scan only) | The maximum number of scans before a full scan is required |
| project-script |          | No | Yes | Yes | A **groovy** script that can be used for deciding the name of the project to create/use in Checkmarx. This is to allow for any client custom lookups and other integrations.  The script is passed a "**request**" object, which is of type **com.checkmarx.flow.dto.ScanRequest**, and must return **String** represeting the **team name** to be used. If this script is provided, it is used for all decisions associated with the determining project name |
| team-script |            | No | Yes | Yes | A **groovy** script that can be used for deciding the team to use in Checkmarx.  This is to allow for any client custom lookups and other integrations.  The script is passed a "request" object, which is of type **com.checkmarx.flow.dto.ScanRequest**, and must return **String** representing the team path to be used. If this script is provided, it is used for all decisions associated with determining project name.
| incremental-threshold | 7 | No* | Yes | Yes (scan only) | The maximum number of days before a full scan is required |
| offline | false | No* | No | Yes (parse only) | Use Table this only when parsing Checkmarx XML, this flag removes the dependency from Checkmarx APIs when parsing results.  This skips retrieving the issue description from Checkmarx. |

### 9.0 Configuration Changes
`checkmarx:`

> `version: 9.0`

> `username: xxxxx`

> `password: xxxxx`

> `client-id: resource_owner_client`

> `client-secret: 014DF517-39D1-4453-B7B3-9930C563627C`

> `scope: access_control_api sast_rest_api`

> `base-url: http://cx.local`

> `multi-tenant: true`

> `configuration: Default Configuration`

> `scan-preset: Checkmarx Default`

> `team: /CxServer/Checkmarx/CxFlow`

> `url: ${checkmarx.base-url}/cxrestapi`

> `preserve-xml: true`

> `incremental: true`

> `#WSDL Config`

> `portal-url: ${checkmarx.base-url}/cxwebinterface/Portal/CxWebService.asmx`

> `#project-script: D:\\tmp\CxProject.groovy`

> `#team-script: D:\\tmp\CxTeam.groovy`

> `#exclude-files:`

> `#exclude-folders:`

**Note:**
* Make sure to include **version: 9.0** (or higher) and **scope:  access_control_api sast_rest_api**
* The Team path must include the unix path separator **/**, the path is for example defined as follows: **/CxServer/Checkmarx/CxFlow**

### Filtering
Filtering, as specified above, is available on the following criteria:
* **Severity** → Severity from Checkmarx
* **Category** → Vulnerability name within Checkmarx
* **CWE** → CWE value from Checkmarx
* **Status** → Urgent | Confirmed
All values are case sensitive as per the output from Checkmarx (i.e. High severity, Stored_XSS, Confirmed)

###Break Build
The configuration can be set or overridden at execution time using the command line (`--cx-flow.break-build=true`) to exit the command line execution flow for a single project result or scan for results that meet the filter criteria.

Note:  This does not apply to WebHooks or for batch cli execution (instance and team).  It only works, if one project result is processed.

