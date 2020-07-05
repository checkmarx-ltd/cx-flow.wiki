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

