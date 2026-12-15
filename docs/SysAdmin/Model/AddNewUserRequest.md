# AddNewUserRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**email** | **string** | Login email of the user. |
**password** | **string** | Login password of the user. |
**name** | **string** | Full name of the user. | [optional]
**is_staff** | **bool** | &#x60;true&#x60; or &#x60;false&#x60; if the user will be an (system) admin. &#x60;false&#x60; by default. | [optional] [default to false]
**is_active** | **bool** | &#x60;true&#x60; or &#x60;false&#x60; if the user could log in. &#x60;true&#x60; by default. | [optional] [default to true]
**login_id** | **string** | Optional login ID. Valid only if the system configuration allows login ID. | [optional]
**id_in_org** | **string** | The team ID of the user, could be a student&#39;s ID or employee ID. String. | [optional]
**phone** | **string** | The phone number of the user. Only 11-digit mobile numbers starting with &#x60;1&#x60; (mainland China format) are accepted. | [optional]

