The ptmerge service is exposed as a RESTful API. All communication with the ptmerge service is done through the following API routes:

* [Start a New Merge](#post-merge)
* [Resolve a Merge Conflict](#post-mergemerge_idresolveconflict_id)
* [Abort a Merge](#post-mergemerge_idabort)
* [Get the Current State of a Merge](#get-mergemerge_id)

***

## POST /merge

Initiates a new merge session. Fully qualified URLs to two FHIR bundles must be provided as query parameters:

* `source1` - The fully qualified URL referencing bundle 1
* `source2` - The fully qualified URL referencing bundle 2

During the merge the two source bundles **will not, and should not be modified in any way**. 

### Request

```
POST /merge?source1=http://fhir.example.com/Bundle/12345&source2=http://fhir.example.com/Bundle/67890
```

The POST body should be empty. Any content in the body will be ignored.

### Responses

| Status | Description  |
|:-------|:-------------|
| `200` | **The merge had no conflicts and succeeded immediately**. The response body contains the complete, merged bundle. |
| `201` | **The merge has one or more outstanding conflicts**. The response body contains a bundle of OperationOutcomes detailing the merge conflicts. |
| `500` | **An unexpected error occurred**. That's all we know. The current state of the merge session is unknown. |

#### `200 OK`: Successful Merge

If a merge succeeds immediately, ptmerge responds with the complete, merged bundle in JSON format:

```json
{
  "resourceType": "Bundle",
  "id": "58939a3188a94d1a28634257",
  "type": "collection",
  "entry": [
    {
      "resource": {
        "resourceType": "Patient",
        "id": "58939a3188a94d1a28634257",
        "name": [{
          "family": ["Abbott"],
      	  "given": ["Clint"]
        }],
        "gender": "male",
        "birthDate": "1950-09-02"
      }
    }
  ]
}
```

#### `201 Created`: Merge With Conflicts 

If a merge has conflicts, ptmerge responds with a bundle of one or more OperationOutcome resources. Each OperationOutcome describes a single [merge conflict](). A new **merge session** is started and the `merge_id` is returned in the `Location` header. A new "target" bundle is created on the host FHIR server and is populated with merged resources as the merge session progresses. The OperationOutcomes in the response are also created on the host FHIR server.

```json
{
  "id": "58939a3188a94d1a28634257",
  "resourceType": "Bundle",
  "type": "transaction-response",
  "entry": [
    {
      "resourceType" : "OperationOutcome",
      "issue" : [{
        "severity" : "information",
        "code" : "informational",
        "details" : {
          "coding": [{
            "system": "http://hl7.org/fhir/ValueSet/operation-outcome",
            "code": "MSG_CREATED",
            "display": "New resource created"
          }],
          "text": "Conflict with Encounter start time"
        },
        "location" : ["Encounter[58939a3188a94d1a28634257].period.start"]
      }]
    }
  ]
}
```

## POST /merge/:merge_id/resolve/:conflict_id

Attempts to resolve a merge conflict. The request body _must_ contain the complete resource that resolves the conflict.

`:merge_id` - The ID referring to the current merge session.

`:conflict_id` - The ID referring to the merge conflict that is currently being resolved. This matches an OperationOutcome ID.

### Request

```
POST /merge/123abc/resolve/456def
```

The POST body must contain the resource that resolves the conflict, in JSON format. For example:

```json
"resource": {
  "resourceType": "Encounter",
  "id": "58939a3188a94d1a28634257",
  "status": "finished",
  "type": [{
    "coding": [{
      "system": "http://www.ama-assn.org/go/cpt",
      "code": "99201"
    }],
    "text": "Office Visit"
  }],
  "patient": {
    "reference": "5a909a318da94d1h28i34236"
  },
  "period": {
    "start": "2012-09-20T08:00:00-05:00"
  }
}
```

### Responses

| Status | Description  |
|:-------|:-------------|
| `200` | **The conflict resolution request succeeded**. This does not necessarily mean that the conflict was resolved. The response body contains a bundle detailing the outcome of the conflict resolution. |
| `404` | **Not found**. The specified merge session or merge conflict does not exist. |
| `500` | **An unexpected error occurred**. That's all we know. The current state of the merge session is unknown. |

#### `200 OK`: The Resolution Request Succeeded

There are three possible outcomes in this scenario:

1. **The last merge conflict in this session was resolved**. The response body contains the complete, merged bundle.

2. **The conflict was resolved, but additional conflicts still exist**. The response body contains the current set of unresolved merge conflicts, as a bundle of OperationOutcomes.

3. **The request was valid, but the conflict was _not_ resolved**. The response body contains the current set of unresolved merge conflicts, as a bundle of OperationOutcomes. This rarely happens, but is possible.

See the examples above for sample response bodies containing a patient bundle or a bundle of OperationOutcomes.

## POST /merge/:merge_id/abort

Terminates an in-progress merge session.

`:merge_id` - The ID referring to the current merge session.

### Request

```
POST /merge/123abc/abort
```

The POST body should be empty. Any content in the body will be ignored.

### Responses

| Status | Description  |
|:-------|:-------------|
| `204` | **The merge was successfully aborted**. The target bundle and all OperationOutcomes that were part of this merge session were also deleted. |
| `404` | **Not found**. The specified merge session does not exist. |
| `500` | **An unexpected error occurred**. That's all we know. The current state of the merge session is unknown. |

## GET /merge/:merge_id

Returns a bundle of the remaining merge conflicts in this merge session.

`:merge_id` - The ID referring to the current merge session.

### Request

```
GET /merge/abc123
```

### Responses

| Status | Description  |
|:-------|:-------------|
| `200` | **The request succeeded**. The response body contains the current set of unresolved merge conflicts, as a bundle of OperationOutcomes. |
| `404` | **Not found**. The specified merge session does not exist. |
| `500` | **An unexpected error occurred**. That's all we know. The current state of the merge session is unknown. |

See the examples above for a sample response body containing a bundle of OperationOutcomes.


