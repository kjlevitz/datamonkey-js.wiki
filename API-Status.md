![datamonkey_logo](https://www.datamonkey.org/assets/img/header-logo.svg)

API Job Status
=========

Common API format
------------
Method: GET

Body: JSON

Response: JSON

Get Status
------------
- _Request URL: http://dev.datamonkey.org/api/v1/status_

Example Body:
```
{
  "method": "FEL",
  "id": "5ef23c1f38c6edc2a03d2b10"
}
```

Example Reply:
```
{
    "completion": "2020-06-23T17:30:12.000Z",
    "id": "5ef23c1f38c6edc2a03d2b10",
    "status": "completed",
    "url": "datamonkey.org/FEL/5ef23c1f38c6edc2a03d2b10"
}
```