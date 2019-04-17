At it's core, PACER provides a mechanism to perform search, analysis, and reporting tasks for lists of patients. We define these tasks as a Jobs, and the JobManagementSystem handles the persistence, maintenance, and scheduling of these tasks. JobManagementSystem. You can access the JobManagementSystem from the publically accessible port ```8082``` on the URI path ```JobManagementSystem/List```

## How to Execute

To create a new job, send a POST request with a json token and the headers as ```Content-Type:application/json```. The keys in the json body should be:

```name```: A referable name for requesting the job later.

```recordType```: The type of record to be generated from the job. For Electronic Case Records, specify "ECR".

```ListType```: An Enum of either ```SINGLE_USE``` or ```PERIODIC```. Defining whether the list will be run once, or periodically. Defaults to ```SINGLE_USE```

```ListRunType```: An Enum of either ```NEW_ONLY```, ```UNFINISHED_ONLY```, or ```ALL```. Defines on runs, which set of patients will be updated with. If ```NEW_ONLY``` is defined, patients that have been newly added to the list are the only ones who are reported. ```UNFINISHED_ONLY``` allows both new patients, and patients whose job had previously error'd to be updated. ```ALL``` allows for all patients to be re-updated.

```List Elements```: A list of patients that consist of this job. Each element is a tuple of ```name``` and ```patientId``` for the name of the patient, and the patientIdentifier.

```Action```: A complex data type that defines what action constitutes creating a record. The Action defaults to "REST call results-manager once a day at 8 AM."

## The Action data structure

Action is another json structure with a few key values defined.

```actiontype```: The type of action to be run. Currently, only ```REST``` exists.

```cronString```: A 6 field cron string to schedule the periodic jobs. Defaults to ```* * 8 * * *``` which is "once a day at 8 AM"

```params```: A JSON object string with required parameters for the given actiontype. For the REST action, ```endpoint```, ```operation```, and ```body``` is automatically generated for ```results-manager:http://results-manager:8080/ResultsManager/case?identifier=${person.id}&firstName=${person.firstName}&lastName=${person.lastName}&cqlType=${list.jobType}``` The ```${}``` markdown is special markdown for the job management system to reference the current patient's identifying information, and the current job's type.