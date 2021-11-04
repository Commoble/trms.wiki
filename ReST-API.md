## API Endpoints

While the API server is running, the following HTTP endpoints are available:

### GET /employees/login
* The request must include username and password in basic auth headers
* If the username or password are invalid, responds with status 404
* If the username and password are valid, responds with status 200 and an [employee response object](#Employee-Response-Object).

### POST /requests
* The request must include valid username and password in basic auth headers
* If credentials are invalid, responds with 404
* The request should include a [reimbursement request request object](#Reimbursement-Request-Request-Object)
* If the request is invalid, a 400 or 404 code will be returned. If the post was successful, the response will include a [reimbursement request response object](#Reimbursement-Request-Response-Object)

### GET /requests
* The request must include username and password in basic auth headers
* If the credentials are invalid, responds with status 404
* Otherwise, responds with a list of [reimbursement request response objects](#Reimbursement-Request-Response-Objects).
* If no query parameters are specified, the list will be the reimbursement requests submitted by the requesting user.
* If the query parameter `type=approvable` is specified, the list will be the reimbursement requests currently approvable by the requesting user.

### GET /requests/new
* Gets information necessary for posting a new reimbursement request.
* The request must include username and password in basic auth headers
* If the credentials are invalid, responds with status 404
* Otherwise, responds with a [new request form object](#New-Request-Form-Object)

### PATCH /requests/:id
* The request must include username and password in basic auth headers
* If the credentials are invalid, responds with status 404
* The patch body will be read as a json object.
* If the patch body json includes the property `"award": true` and the patching user is authorized to award the request specified by the `id` path parameter, then the request will be awarded.
* If the patch is successful, status 200 will be returned
* If the patch fails, status 400, 404, or 422 will be returned

### POST /approvals
* The request must include username and password in basic auth headers
* If the credentials are invalid, responds with status 404
* The request body must be an [approval request object](#Approval-Request-Object) json
* If the post fails, status 400 or 404 will be returned
* Otherwise, responds with a [approval response object](#Approval-Response-Object) json


## JSON formats

### Employee Response Object
```json-lenient
{
  "name": string // The name of the employee.
}
```

### Reimbursement Request Request Object
```json-lenient
{
  "eventType": int, // Must be the id of a valid event type. Event types are supplied using GET /requests/new,
  "gradingFormat": int, // Must be the id of a valid grading format. Grading formats are supplied via GET /requests/new,
  "eventDate": string, // Must be a timestamp in unix epoch milliseconds,
  "eventDescription": string,
  "eventCost": string, // Must be an amount in american dollars and (optionally) cents, e.g. 32.44 or 500
  "workRelatedJustification": string,
  "passingGrade": string,
  "workTimeMissed": string
}
```

### Reimbursement Request Response Object

```json-lenient
{
  "requestType": int, // id of the new request
  "employeeID": int, // id of the requesting employee
  "employeeName": string, // name of the requesting employee
  "eventTime": string, // time of the event in unix epoch milliseconds
  "submissionTime": string, // time of the reimbursement request's submission in unix epoch milliseconds
  "eventTypeID": int, // ID of the event type
  "eventTypeName": string, // Name of the event the user seeks reimbursement for
  "eventAddress": string, // Location of the event
  "eventDescription: string, // Description of the event
  "eventCost": string, // An amount in american dollars and (optionally) cents, e.g. 32.44 or 500
  "reimbursementAmount": string, // Projected reimbursement in american dollars and (optionally) cents
  "gradingFormatID": int, // ID of the grading format of the event
  "gradingFormatName": string, // Name of the grading format
  "passingGrade": string, // Passing grade for the event
  "workRelatedJustification": string,
  "workTimeMissed": string,
  "approvals": list // List of Approval Response Bodies representing the approvals submitted for this request
}
```

### Approval Request Object
```json-lenient
{
  "requestID": int, // the ID of the request being approved
  "approved": boolean, // approved if true, denied if false
  "comments": string
}
```

### Approval Response Object
```json-lenient
{
  "approver": string, // Name of the approving user
  "approvalLevel": string, // "SUPERVISOR", "DEPARTMENT", or "BENCO"
  "approved": boolean, // approved if true, denied if false
  "approvalDate": long int, // timestamp of the approval in unix epoch milliseconds
  "comments": string // approver comments
}
```

### New Request Form Response Object
* The New Request Form Response provides information needed to post a new request form
```json-lenient
{
  "remainingReimbursement": int, // amount of reimbursement remaining for the requestor for the year, in american cents
  "eventTypes": list, // list of Event Type Response Bodies
  "gradingFormats": list, // list of Grading Format Response Bodies
}
```

### Event Type Response Object
```json-lenient
{
  "eventTypeID": int, // ID of the event type
  "name": string, // name of the event type
  "coveragePercentage": int // coverage percentage of the event type, e.g. 70 => 70%
}
```

### Grading Format Reponse Object
```json-lenient
{
  "formatID": int, // ID of the grading format
  "name": string, // name of the grading format
  "defaultPassingGrade": string,
  "maximumGrade": string,
  "requiresPresentation": boolean // whether the event grading format requires presenting a presentation to a supervisor
}
```
