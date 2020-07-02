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


