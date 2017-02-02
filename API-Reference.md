The ptmerge service is exposed as a RESTful API. All communication with the ptmerge service is done through this API using the routes described below:

## POST /merge

Initiates a new merge session. Fully qualified URLs to two FHIR bundles must be provided as query parameters:

* `source1` - The fully qualified URL referencing bundle 1
* `source2` - The fully qualified URL referencing bundle 2

### Example

`POST /merge?source1=http://fhir.example.com/Bundle/12345&source1=http://fhir.example.com/Bundle/67890`




