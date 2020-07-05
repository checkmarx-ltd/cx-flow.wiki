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


