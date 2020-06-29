## WebHook WebService
Running CxFlow as a web service will enable registering WebHook Push and Pull/Merge events in GitHub, GitLab, Bitbucket (Cloud/Server) to drive scanning automation.



1. Webhook is registered at the namespace level (aka group, organization) or at the individual project/repository level within GitLab, GitHub, or Bitbucket using a shared key/token and pointing to the Automation Service
1. Developer commits code (PUSH Request)
1. WebHook submits a request to the Service along with commit details
1. All developers identified within the commit(s) of a PUSH request are notified via email that the scan has been submitted (note: email can be disabled)
1. Service determines if the branch is applicable to the service (see Branch details below)
1. Service creates a new team (if multi-tenant mode is on) and a project for the particular organization/repository within Checkmarx.  If a project already exists with the same name, the existing project is used
1. Project is set to use specific scanning rules (Preset)
1. Repository details are updated in the project within Checkmarx
1. Scan request is submitted for the project in Checkmarx
1. Service monitors the state of the scan, and waits until it is finished
1. Once scan is finished, a report is generated and retrieved by the Service
1. Findings are filtered based on defined criteria (see Filter details below)
1. Service sends an email notification to all committers that scan is complete
> a. Email includes direct links to issues based on Filtering
14. Service publishes findings to defined Bug Tracking tool
> a. Issues are collapsed (multiple issues of the same type in the same file are updated within 1 ticket) - See Bug Tracking details below.
> a. Tickets are closed if the issue is remediated on next iteration of scan.
> a. Tickets are re-opened in the event an issue is reintroduced.
> a. All references within a ticket must be addressed before the Ticket is closed.
.
## Command Line
### Parse
The Parse mode uses the Checkmarx Scan XML as input to drive the automation.



Existing CI/CD pipeline executes flow in Jenkins, bamboo, GitLab, etc - pulls code, submits code to Checkmarx (through plugin, CLI, SDK) and produces XML results file
Automation executable ingests the XML  
Findings are filtered based on defined criteria (see Filter details below)
Automation executable publishes findings to defined defect management tool
Issues are collapsed (multiple issues of the same type in the same file are updated within 1 ticket) - See Bug Tracking details below
Tickets are closed if the issue is remediated on next iteration of scan
Tickets are re-opened in the event an issue is reintroduced
All references within a ticket must be addressed before the Ticket is closed
 