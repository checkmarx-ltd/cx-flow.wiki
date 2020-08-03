# SCA Filters

SCA filtering has 2 sections: **filter-severity** & **filter-score**:

![SCA filers](https://user-images.githubusercontent.com/59255591/89200123-406ff800-d5b8-11ea-9536-92f2b239cc15.png)


* **Filter Severity:** is a list type and can have multiple values <span style="color: green"> high, medium, low </span> regardless the order and not case sensitive. When applying this filter the SCA results vulnerabilities will be sanitized according to the severities defined filter.  
  * **Special cases:**
     * Filter not defined: in that case the severity filter won’t be applied and the returned results will contain all scan severities.
     * Unrecognized filter defined: in that case this filter value will be ignored.

* **Filter Score:** is a double value starting from ‘0.0’.
  * Special cases:
     * Negative value will be ignored.
     * Filter not defined: in that case the score severity won’t be applied and the returned results will contain all scan scores.

* **Combined filters:** In case both severity & score filter were defined, the returned results will contain only vulnerabilities which apply both conditions.
* **Backwards Compatibility:** in case none of the filters were defined, the returned results won’t be sanitized and all scan’s results will be returned