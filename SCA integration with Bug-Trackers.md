#SCA integration with Bug-Trackers
SCA integration supports tickets management with the following bug trackers :
* Jira
* GitLab
* Azure
* Github

The tickets format is the same for each of the bug trackers.

###Open Tickets in Jira

CxFlow can open Jira tickets according to SCA scan results.

Currently CxFlow open a bug per vulnerability severity found in a package

* For each vulnerability type that was found in a package in specific project - CxFlow will open a separated ticket

Ticket title structured from the following structure:

<**Severity**> Risk Vulnerability: < **vulnerabilityId** > in <**package name and version**> @ <**Repo.branc**

Cx-Flow SCA scans Jira’s tickets are based on both **vulnerabilityId & PackageId**.

That means each vulnerabilityId with different packageId will have it’s own ticket.

We can see the following correlation between pull request summary on GitHub to the Jira tickets mechanism:

**GitHub pull request summary example:**
![sca pull request summary](https://user-images.githubusercontent.com/59255591/89198517-01d93e00-d5b6-11ea-98da-e8d15a0cc0b7.png)

<span style="color: red"> On the red section: </span> there are 2 vulnerabilities, each with the same Id, but each one has a different package. Hence - we expect to have 2 matching tickets on Jira side.

<span style="color: blue"> On the blue section: </span> there are 4 vulnerabilities, each with a different Id, but each one has the same package. Hence - we expect to have 4 matching tickets on Jira side.

Jira tickets example:

![2](https://user-images.githubusercontent.com/59255591/89182156-db0f0d80-d59d-11ea-88f2-ef5634739514.png)






 
