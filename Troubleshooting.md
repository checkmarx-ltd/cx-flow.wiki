## Common Issues
This section refers to common issues that users are facing.

### SSL/TLS
If any of the connecting components are using an internal CA or self-signed certificate, the Java Runtime in use must trust the appropriate certificates.  Information on this can be found in the JRE folder of the installed Java Runtime, and there under **lib/security**. The Java trust store is typically named **cacerts** and has a default passphrase of **changeit** - note, this is outside of the control of Checkmarx and CxFlow.

### XML Encoding
There have been cases when the Checkmarx REST API responds with XML that is not well encoded, and some defensive programming logic has been introduced to remove non-UTF-8 compatible characters.  This issue surfaces from time to time and detailed logging is required to find the exact problem - See below.

### Debugging
Debug logs can be enabled by adding the following configuration to the yaml (_application.yml_, or _application-<profile>.yml_) properties or by adding additional command line arguments when launching.

#### YAML Configuration
`logging:`

> `file:`

> > `name: cx-flow.log`

> `level:`

> > `com:`

> > > `checkmarx:`

> > > > `flow:`

> > > > > `cmd: TRACE`

> > > > > `service: TRACE`

> > > > > `controller: TRACE`

> > `org:`

> > > `apache:`

> > > > `http:`

> > > > > `wire: TRACE`

> > > `springframework:`

> > > > `web:`

> > > > > `client:`

> > > > > > `RestTemplate: TRACE`


#### Log Grouping
Events that drive scanning/results feedback are given a unique ID and that ID is passed through the various logs to ensure you can make an link between all of the events.

`2019-06-23 20:06:53.606  INFO 19980 --- [  restartedMain] c.c.f.CxFlowRunner                        [u9UzT5SU] : Executing scan process`

`2019-06-23 20:06:53.607  INFO 19980 --- [  restartedMain] c.c.f.CxFlowRunner                        [u9UzT5SU] : Initiating scan using Checkmarx git clone`

`2019-06-23 20:06:53.607  INFO 19980 --- [  restartedMain] c.c.f.CxFlowRunner                        [u9UzT5SU] : Git url: https://github.com/Custodela/Riches.git`

`2019-06-23 20:06:53.614  INFO 19980 --- [  restartedMain] c.c.f.s.CxService                         [u9UzT5SU] : Logging into Checkmarx http://localhost:8100/cxrestapi/auth/identity/connect/token`

`2019-06-23 20:06:53.730  INFO 19980 --- [  restartedMain] c.c.f.s.CxService                         [u9UzT5SU] : Retrieving Cx presets`

`2019-06-23 20:06:53.748  INFO 19980 --- [  restartedMain] c.c.f.s.CxService                         [u9UzT5SU] : Found preset Checkmarx Default with ID 36`

`2019-06-23 20:06:53.748  INFO 19980 --- [  restartedMain] c.c.f.s.CxService                         [u9UzT5SU] : Retrieving Cx engineConfigurations`

`2019-06-23 20:06:53.755  INFO 19980 --- [  restartedMain] c.c.f.s.CxService                         [u9UzT5SU] : Found xml/engine configuration Default Configuration with ID 1`

`2019-06-23 20:06:53.755  INFO 19980 --- [  restartedMain] c.c.f.s.FlowService                       [u9UzT5SU] : Overriding team with \CxServer\SP\Checkmarx\Custodela1111`

**Note**: **u9UzT5SU** is the unique event ID in this sample.

#### Command Line Arguments
`<cx-flow command> --logging.level.org.springframework.web.client.RestTemplate=TRACE --logging.level.com.checkmarx.flow.service=DEBUG --logging.level.org.apache.http.wire=TRACE`

