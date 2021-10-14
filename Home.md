Welcome to the PACER wiki!
## Introduction
PACER is a microservice framework for FHIR enabled Electronic Health Records (EHR). PACER is a provider-controlled data-access flow; for the purpose of augmenting Electrion Case Records(ECRs) with medical data from the EHR. PACER assumes the EHR provides a FHIR endpoint (http://www.hl7.org/fhir/stu3/), where PACER can automatically resolve patients, find relevant case information, ensure proper access to the data is maintained, and returns the data to the end client user. To help better secure access to the EHR, PACER contains filtering operations, a CQL engine for generating and managing the FHIR queries, along with some supplemental services needed to handle the complexities of local EHR access.
PACER is made up of 10 components: cql-execution-service, cqlStorage, db, fhir-filter, jobManagementSystem, omoponfhir-concept-mapping-service, resultsManager, and swagger-docs. Each of these services provides a single role within the system.
## Micro-Service Components
* Cql-Wxecution-Service: This is the clinical-quality-language scripting engine that runs the CQL script for a given patient context. This is the service that interacts with the FHIR server the most. No public network access is available to this component.
* CqlStorage: A RESTful API service that maintains a set of all available CQL scripts that the cql-exectution-service can use. The admins of PACER can create and update new CQL scripts here, in order to facilitate live-maintenance of the data access. This service can be accessed on port ```8080``` and URL ```/CQLStorage/CQL```
* db: A postgres database that both cqlStorage and jobManagementSystem use as their internal storage machines. No public network access is available from this component.
* fhir-filter: A Restful API filtering tool that allows the PACER administration to redact and remove information from reporting, before any output is generated. This ensures that any potential sensitive data cannot leave the EHR. This service can be accessed on port ```8081``` and URL ```/fhirfilter/```
* jobManagementSystem: A Restful API service that ingests lists of patients, a form type, and a scheduled cron timer in order to marshall various persistent patient jobs. This is the main entry point for Health Department to request information on patient sets. This service can be _publically_ accessed on port ```8082``` and URL ```/JobManagementSystem/List/```
* resultsManager: A Restful API that acts as the main controller for the PACER flow. jobManagementSystem makes requests to the resultsManager system to generate the output reports. This service cannot be accessed publically
* swagger-docs: This is a UI service that hosts the swagger documention for the previous services. It lives on port ```8083``` and you can access the documentation at ```/?url=http://<localhost>/<path-to-yaml-file>```
* translate-concept: An auxillary fhir server used for the purpose of mapping generic system codes into the local code space. Using the /ConceptMap/$lookup fhir endpoint.

## Supplemental Utilities
* CQLValueSetExpander: A CLI tool for parsing CQL valuesets, expanding them from 
> Please note that only ```/JobManagementSystem/List/``` API with port 8082 needs to be opened on the firewall. Other accessible APIs are for operation and management of PACER and should ONLY be accessible within the provider network.

## Quick Testing
Using any Restful Client app, POST to ```http(s)://<host>:8082/JobManagementSystem/List/``` with the following content in the body. Please have **context-type: application/json** in the header, as well as the applied basic authentication header of **Authorization: Basic <hashkey>**. 

```
{
	"name" : "<Job Name>",
	"jobType": "ECR",
	"listType": "SINGLE_USE",
	"listElements":[{
		"referenceId":"<Patient Identifier System>|<Patient Identifier Code>",
		"recordId": "<Existing ECR Record Id>",
		"name": "<firstname> <lastname>",
		"labOrderDate": "<laborderdate>"
	}]
}```

### Using Patient Identifiers for referenceId style.
PACER follows the fhir convention for [Patient Identifier Token search parameters](https://www.hl7.org/fhir/search.html#token). In order to search the base FHIR system correctly, a correctly formatted patientIdentifier must be provided: ```"referenceId":"http://somebasesystem.somewhereurl|12345"```