Welcome to the com.castsoftware.uc.sendcrypto.blackboxes wiki!
>Warning: The Extension described in this document is delivered as-is. This Extension is made available by CAST User Community and governed by Open Source License. Please consider all necessary steps to validate and to test the Extension in your environment before using it in production.        
The extension is published under GNU LGPL v3 open source license

# Table of content
- [Introduction](#introduction)
- [In what situation should you install this extension?](#situation)
- [CAST AIP versions compatibility](#AIPcompatibility)
- [Supported DBMS servers](#SupportedDBMS)
- [Configuration instructions](#Configuration)
- [Operation instructions](#Operation)
   - [Source preparation and analysis configuration instructions](#preparation)
   - [Analysis processing](#Analysis)
   - [Checks to be performed upon analysis](#Checks)
- [What results can you expect?](#expect)
   - [List of quality rules](#rules)
- [Known issues](#KnownIssues)
- [Limitations and potential enhancements](#Limitations)
- [Release Notes](#RNs)

<a name="introduction"></a>
# Introduction 
This extension provides a blackbox file defining additional `sendCrypto methods` from several frameworks not covered by the standard configuration. The extension defines these methods as target for [cast#lib]Network.sendCrypto.

<a name="situation"></a>
# In what situation should you install this extension?
When your JEE application uses some libraries having sendCrypto methods, and you want to enable User input check Data flow analyzer with accurate results for the rule 8424 : **Avoid using hard-coded HMAC keys**.

How can one notice such a configuration is required ?
When a `sendCrypto method` is listed in the SecurityAnalyzer.log after the message :    
**`2020-03-28 15:39:27,170 INFO  SecurityAnalyzer.BlackboxDynamic BlackboxInputsAndTargets Method without neither implementation nor definition for the current flaw search:`**    
Please note that `sendCrypto method` are usually named: `set_Key` in the .Net world (auto-implemented Key property)

**List of supported libraries and classes** (partial support) for the last release :    

| Library name             | class package name                        | promoted in AIP since V. |
| -------------------------|:----------------------------------------- |:----------------------- |
| System.Security.Cryptography| TripleDESCryptoServiceProvider         | not yet |
| System.Security.Cryptography| TripleDES                              | not yet |
| System.Security.Cryptography| SymmetricAlgorithm                     | not yet |


**Upside** (not yet implemented)

| Library name             | class package name                        | status                  |
| -------------------------|:----------------------------------------- |:----------------------- |
| Apache Commons Codec     | org.apache.commons.codec.digest.HmacUtils | not yet defined|   
| Bouncy Castel            | to be determined                          | not yet defined|     
| Java Cryptographic Extension (JCE) | javax.cypto.Cipher              | not yet defined|     
| Spring Security          | org.springframework.security. TBD         | not yet defined|
| System.Security.Cryptography| TripleDESCng                           | not yet |
| System.Security.Cryptography| derived classes of SymmetricAlgorithm  | not yet |
| JSON Web Token support for the JVM 0.4 API| io.jsonwebtoken.JwtParser.setSigningKey()  | not yet |
| Spring Security OAuth2 client | org.springframework.security.oauth2.client.OAuth2RestTemplate  | not yet |

and more to come as soon as reported by observation in the field and systematic researches


<a name="AIPcompatibility"></a>
# CAST AIP versions compatibility

This extension is compatible with **all AIP versions from 8.3.15** and above, and will be also in future versions.

<a name="SupportedDBMS"></a>
# Supported DBMS servers

This extension is compatible with the following DBMS servers (hosting the Analysis Service):

| CAST AIP release       | CSS2 and CSS3 | Oracle | Microsoft |
| -----------------------|:-------------:|:------:|:--------: |
| All supported releases |   ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)  |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)   |    ![Supported](https://github.com/CAST-Extend/resourceALT/blob/master/check.png)    | 


<a name="Configuration"></a>
# Configuration instructions

Once registered, this extension is integrated to the normal process of CAST analysis.

<a name="Operation"></a>
# Operation instructions

<a name="preparation"></a>
## Source preparation and analysis configuration instructions
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Analysis"></a>
## Analysis processing

Analysis will be conducted as follow:       
Follow the process described in [Dataflow SME kit](https://extend.castsoftware.com/V2/packages/com.castsoftware.labs.dataflow.sme.kit)

<a name="Checks"></a>
## Checks to be performed upon analysis

As for any analysis, the following checks must be performed in order to ensure correct results:       
* Check the logs described below:     
**SecurityAnalyzer log**     
1) Check that the custom blackbox named **`sendCredentials_addon_2.1.0`** (version will vary) has been loaded correctly as follow:              -- log extract to be replaced after first tests --

2018-11-27 23:27:46,500 INFO  CastIL.Application AddBlackbox Adding blackbox C:\ProgramData\CAST\CAST\Extensions\com.castsoftware.uc.sendcredentials.blackboxes.2.1.1\configuration\blackboxes\sendcredentials.blackbox.xml
2018-11-27 23:27:46,505 INFO  CastIL.Blackboxes.BlackBoxHelper **Validate Validating sendCredentials_addon_2.1.0**
2018-11-27 23:27:46,506 WARN  CastIL.Blackboxes.BlackboxTranslator InstallMethod A method overrides that existing method: [cast#lib]Network.sendCredential([cast#lib]!!0)
   
...    


2) Check that the search **Process flaw 22 of 23: Hard-coded cryptographic key** has couple of entrypoints (the number of calls to `sendCrypto` target methods like setKey() and the like . This is the number of flaw searches.     
**`Tested= 0 entrypoints, Found= 0 flaws`**     would be the sign that either the application does not use any of the predefined method not from this add-on, or that the blackbox did not apply correctly.


<a name="expect"></a>
# What results can you expect?

Flaw search for QR "Avoid using hard-coded HMAC keys" will have a wider coverage for .Net and JEE applications.
This increases the accuracy by reporting violation that were not detected previously (false negative).   

<a name="rules"></a>
## List of quality rules

none


<a name="KnownIssues"></a>
# Known issues

- none

<a name="Limitations"></a>
# Limitations and potential enhancements
   
- Add `sendCrypto` methods of libraries listed in `Upside` paragraph above (just after the table listing the coverage)    
  

<a name="RNs"></a>
## Release Notes

## Version 1.0.0 Release Notes
* Initial publication
* Define 1 skeleton for a .Net method, to be completed during the pilot (even after a Manage Extension)

## Version 1.0.1 Release Notes
* Private release  

## Version 1.0.2 Release Notes
* Adding set_Key() method for 3 MS System.Security.Cryptography classes    

## Version 1.0.3 Release Notes
* Fix loading WARN in version 1.0.2 : 2 blaxkbox files were incorrectly named. File extension must be .blackbox.xml    

## Version 1.0.4 Release Notes
* Fix typo in class name (java)  