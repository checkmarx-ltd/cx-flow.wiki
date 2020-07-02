##  Understanding the Data
Checkmarx results are processed according to the following [scheme](https://checkmarx.atlassian.net/wiki/download/attachments/1276543114/cx.xsd?version=1&modificationDate=1557257271078&cacheVersion=1&api=v2).

The breakdown of the XML includes the following:

**Query→ Result→ Path**

Issues are filtered based on the criteria found in the main configuration of CxFlow along with any particular overrides (severity, category, cwe, status).  From the XML structure, the **Source** identifier is the main tracking element.  The **Vulnerability+File** path is the key, and as additional line references are found for the same key, it is appended to the same issue reference.  See the development section for details on the ScanResults/Issue object structure.

The best fix location would be a more appropriate value to track, which is currently unavailable.

### False Positives
The feedback channels are representing only.

### Jira
Jira has the most complex configuration use case as it supports a variety of custom fields, custom workflows and custom transitions.

`jira:`

> `url: https://xxxx.atlassian.net`

> `username: xxxx`

> `token: xxxx`

> `project: SS`

> `issue-type: Application Security Bug`

> `priorities:`

> > `High: High`

> > `Medium: Medium`

> > `Low: Low`

> > `informational: Lowest`

> `pen-transition: In Review`

> `close-transition: Done`

> `open-status:`

> > `- To Do`

> > `- In Progress`

> > `- In Review`

> `closed-status:`

> > `- Done`

> `fields:`

`#   - type: cx #[ cx | static | result ]`

`#     name: Platform # cx custom field name | cwe, category, severity, application, *project*, repo-name, branch, repo-url, namespace, recommendations, loc, site, issueLink, filename, language`

`#     jira-field-name: Application`

`#     jira-field-type: label #[ security | text | label | single-select | multi-select ]`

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

#### Priorities
`priorities: `

> `High: High`

> `Medium: Medium`

> `Low: Low`

> `informational: Lowest`

The value on the left side reflects the Checkmarx severity. The value to the right reflects the priority assigned to the respective issue in Jira.

#### Transitions
It is very important that issues driven by CxFlow have the ability to transition to and from the open or close transition states regardless of what state the issue is in.  In the event that an issue cannot use the appropriate transition defined, it will fail.

`open-transition: In Review`

`close-transition: Done*`

`open-status:`

> `- To Do`

> `- In Progress`

> `- In Review`

`closed-status:`

> `- Done`

* open-transition → this is the transition to apply to an issue when re-opening an issue 
* close-transition → this is the transition to apply to an issue when closing an issue 
* open-status → this is a list of the available status an issue can be in that indicate the issue is still in open state according to Jira
* closed-status → this is a list of the available status an issue can be in that indicate the issue is still in closed state according to Jira

#### Fields
* **type**
> * **static**: Used for static values (specifically requires a jira-default-value to be provided)
> * **cx**: Used to map specific Checkmarx Custom Field values
> * **result**: Used to map known values from Checkmarx results or repository/scan request details.  Refer to the Result values below.
* **name**: If cx reflects the type, it is the name of the custom field within Checkmarx
> * If **result** is provided as type, the name must be one of the following:

`application - Command line option --app`

`project - Command line option --cx-project`

`namespace - Command line option --namespace`

`repo-name - Command line option --repo-name`

`repo-url - Command line option --repo-url`

`branch - Command line option --branch`

`severity - Severity of issue in Checkmarx`

`category - Category of issue in Checkmarx`

`cwe - CWE of issue in Checkmarx`

`recommendation - Recommendation details based on Mitre/Custom Wiki`

`loc - csv of lines of code`

`issue-link - Direct link to issue within Checkmarx`

`filename - Filename provided by Checkmarx issue`

`language - Language provided by Checkmarx issue`

`similarity-id - Cx Similarity ID`

* **jira-field-name** - Custom field name in Jira (readable name, not Custom field name)
* **jira-field-type** - Type of custom field in Jira:
> * _label_ (if using static or cx values, the CSV format is used and broken into multiple labels)
> * _text_ (applies to many custom field types: url, text box, text, etc
> * _multi-select_ (the CSV format is used and broken into multiple select values)
> * _single-select_
> * _security_ (used for issue security levels)
* **jira-default-value** - Static value if no value can be determined for the respective field (Optional)

## Custom Bug Trackers
Refer to the [development section](https://github.com/checkmarx-ltd/cx-flow/wiki/Development) for the implementation approach.
To use one of the Custom Bug Trackers, the cx-flow tag within the application yaml config must have the specified Spring Boot bean under `bug-tracker-impl`:

`cx-flow:`
> `contact: admin@cx.com`
> `bug-tracker: Json`
> `bug-tracker-impl:`
> > `- CxXml`
> > `- Csv`
> > `- Json`
> > `- GitLab`
> > `- GitHub`

Valid options for `bug-tracker-impl` are currently the following ones:
* CxXML 
* Csv
* Json
* GitHub
* GitLab
* Azure
* GitLabDashboard

## Azure DevOps WorkItems
Azure DevOps workitems only support an issue body/description.  Custom/template field values are not available at this time.  The available issue-type values are built/tested around issue and impediment (Scrum)


## GitLab Issues


