Translate ConceptMapping Service is a service to provide concept mapping. If the local coding system is used in the EHR/FHIR, then the local concept code mapping can be loaded and provided as a mapping service API. This is based on the FHIR STU3. See https://www.hl7.org/fhir/STU3/conceptmap-operations.html#translate for detail on the operation. 

## Translate Services
Service provides 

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