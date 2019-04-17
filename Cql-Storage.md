Cql Storage is a simple Restful Interface for storing CQL scripts by name. It's a very simple restful interface. CQLStorage's endpoint is available on port ```8080``` at URL endpoint ```CQLStorage/CQL```

## Supporting new record types.

By default, the results-manager will try to match job-types to named CQL records from the CQLStorage service. Please keep the names of the CQL scripts matching the job-types that you are supporting.

## Automatic Startup Import

By default, CQLStorage will load all scripts located at ```cqlstorage/src/main/resources/*.cql``` into the database on boot-up. If you don't want to go through the hassle of manually loading scripts during run-time, simple drop your plaintext script in a format similar to the [cqlstorage/src/main/resources/ECR.cql](https://github.com/gt-health/PACER/blob/master/cqlstorage/src/main/resources/ECR.cql) file.

## How To Execute

To create/update a CQL script, create a POST request with a json token with the headers ```Content-Type:application/json``` and the following keys in the json body:

```name```: the referable plaintext name for the CQL script. Note that results manager ties the list type to the CQL name, so to support

```body```: the plaintext CQL script in it's entirity. In order to keep our scripts managable, please lint all text meta-characters from the script before importing.

To retrieve a CQL script, create a GET request with the following url parameter:

```name```: the referable plaintext name for the CQL script.