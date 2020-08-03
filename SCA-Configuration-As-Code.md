SCA Configuration As Code
=========================

Cx-Flow supports configuration as code for both SAST & SCA scans.

**Available overrides for SCA properties:**
**additionalProperties:**
 - vulnerabilityScanners


**sca:**
* appUrl
* apiUrl
* accessControlUrl
* tenant
* thresholdsSeverity
* thresholdsScore
* filterSeverity
* filterScore

Example for SCA config file content:
-----------------------------------

```json
{
    "additionalProperties": {
        "cxFlow": {
			"vulnerabilityScanners": ["sca", "sast"]
        }
    },
	"sca": {
		"appUrl": "sampleAppUrl",
		"apiUrl": "sampleApiUrl",
		"accessControlUrl": "sampleAccessControlUrl",
		"tenant": "sampleTenant",
		"thresholdsSeverity": {
			"HIGH": 10,
			"MEDIUM": 6,
			"LOW": 3
		},
		"thresholdsScore": 8.5,
		"filterSeverity": ["high", "medium", "low"],
		"filterScore": 7.5
	}
}

```

