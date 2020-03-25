ResultsManager is the main controller for the PACER server. It act as the centralized component to use all the other  microservices in order to craft the Electronic Case Report (ECR) from the EHR data.

How to Execute
To create a new ECR record for a patient, send a POST request to ```<hostname>:8083/case``` with a json token and the headers as Content-Type:application/json. Use uri params:

identifier: The system identifier used in the EHR for this patient. **IMPORTANT NOTE**: This is not the fhir id, but the searchable patient identifier exposed by the EHR. This parameter is required

firstName: The first name of the patient.

lastName: The first name of the patient.

ecrId: If the record had previously been created in ResultsManager, you can pass an ecrId record to work and update from that previous record.

labOrderDate: The date of the initial lab order that entered the record for this patient.