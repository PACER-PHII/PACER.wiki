Translate ConceptMapping Service is a service to provide concept mapping. If the local coding system is used in the EHR/FHIR, then the local concept code mapping can be loaded and provided as a mapping service API. This is based on the FHIR STU3. See https://www.hl7.org/fhir/STU3/conceptmap-operations.html#translate for detail on the operation. 

## Translate Services
Service provides one code system to another code system(s) conversion. 

## How to execute
[fhirUrl]/ConceptMap/$translate?system=<source_codesystem>&code=<source_code>&targetsystem=<target_codesystem>

example:
https://apps.hdap.gatech.edu/gt-fhir/fhir/ConceptMap/$translate?system=http://www.nlm.nih.gov/research/umls/rxnorm&code=311040&targetsystem=http://hl7.org/fhir/ndfrt

Result of the example:
```
{
  "resourceType": "Parameters",
  "parameter": [
    {
      "name": "result",
      "valueBoolean": true
    },
    {
      "name": "match",
      "part": [
        {
          "name": "equivalence",
          "valueCode": "equivalent"
        },
        {
          "name": "concept",
          "valueCoding": {
            "system": "http://hl7.org/fhir/ndfrt",
            "code": "4014955",
            "display": "INSULIN,ASPART,HUMAN 100 UNT/ML INJ"
          }
        }
      ]
    }
  ]
}
```

## Pass-thru execute
If FHIR server has translate operation available, environment variable can be set to enable pass-thru and use provider's own translate operation. Use the following environment variable to enable this in the translate ConceptMapping service container.


AUTH_TYPE                   Basic [username]:[password]<br>
MAPPING_TERMINOLOGY_URL     [fhirUrl]/ConceptMap/


[username]:[password] is what fhirUrl server is using. If Basic Auth is not used, set AUTH_TYPE = 'none'. 

If MAPPING_TERMINOLOGY_URL is set to 'none', pass-thru will not be used. If pass-thru fails for either incorrect url or server problem, then local database (OMOP's Concept table) will be used for the translation.