Cql-Execution-Service is the an engine that executes clinical quality language(CQL) scripts against a FHIR server. The purpose of this documentation is not to teach you clinical quality language, but a great video tutorial starting point can be found here: https://www.youtube.com/watch?v=DURLH2ZkCNI. Some great resources on suggestions for how to design CQL scripts can be found here: https://github.com/esacinc/CQL-Formatting-and-Usage-Wiki/wiki

CQL has no notion of FHIR directly, but the cql-engine has a FHIR plugin that we enable within the script like so: ```using FHIR version '3.0.0'```

## Terminology Services
Throughout CQL code, you will often need to reference codesystems and valuesets, such as ```codesystem "ICD9PROC": 'http://hl7.org/fhir/sid/icd-9-proc'``` and ```valueset "Chlamydia": '2.16.840.1.113883.3.464.1003.112.12.1003'```, while also defining specific codeable concepts, such as:
```
define "Transfusion Procedures": Concept {
Code '99.04' from "ICD9PROC",
Code '99.05' from "ICD9PROC"
}
```
Using a terminology server such as one defined at ```https://cts.nlm.nih.gov/fhir/```, the cql execution service can **automatically** expand the concept set, to include all related concepts-codes for any given concept definition. If you wish to use a different terminology service, please reference the README.md file for how to update the configuration.

## How to execute
Cql-Execution-Service's service is initiated by a private REST POST call to ```/evaluate```. With a JSON token in the body containing the following keys.

```code```: contains the full plaintext UTF-8 compatible cql script

```dataServiceUri```: The Base FHIR URL for the data provider. This is the EHR's URL

```terminologyServiceUri```: The Base FHIR URL for the terminology provider.

```terminologyUser```: The basic authentication username for that terminology provider, if applicable.

```terminologyPass```: The basic authentication password for that terminology provider, if applicable.

```terminologyUser```: The basic authentication username for the EHR, if applicable.

```terminologyPass```: The basic authentication password for the EHR, if applicable.

```patientId```: The resource ID for the patient. This must be the internal resource ID of the patient, not an identifier.

## CQL Warning
For all CQL scripts you write with the FHIR plugin, you must use the ```context Patient``` definition to query resources that contain a search paramater ```SP_PATIENT```