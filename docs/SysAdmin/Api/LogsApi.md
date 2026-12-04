# SeaTable\Client\LogsApi

Retrieve logs

All URIs are relative to https://cloud.seatable.io, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**deleteVirusFile()**](LogsApi.md#deleteVirusFile) | **DELETE** /api/v2.1/admin/virus-files/{virus_id}/ | Delete Virus File |
| [**listAbuseReports()**](LogsApi.md#listAbuseReports) | **GET** /api/v2.1/admin/abuse-reports/ | List Abuse Reports |
| [**listAuditLogs()**](LogsApi.md#listAuditLogs) | **GET** /api/v2.1/admin/audit-logs/ | List Audit Logs |
| [**listEmailLogs()**](LogsApi.md#listEmailLogs) | **GET** /api/v2.1/admin/email-sending-logs/ | List Email Logs |
| [**listFileAccessLogs()**](LogsApi.md#listFileAccessLogs) | **GET** /api/v2.1/admin/file-access-logs/ | List File Access Logs |
| [**listGroupMemberAuditLogs()**](LogsApi.md#listGroupMemberAuditLogs) | **GET** /api/v2.1/admin/group-member-audit/ | List Group Member Audit Logs |
| [**listLoginLogs()**](LogsApi.md#listLoginLogs) | **GET** /api/v2.1/admin/logs/login-logs/ | List Login Logs |
| [**listRegistrationLogs()**](LogsApi.md#listRegistrationLogs) | **GET** /api/v2.1/admin/registration-logs/ | List Registration Logs |
| [**listVirusFiles()**](LogsApi.md#listVirusFiles) | **GET** /api/v2.1/admin/virus-files/ | List Virus Files |
| [**updateAbuseReport()**](LogsApi.md#updateAbuseReport) | **PUT** /api/v2.1/admin/abuse-reports/{abuse_report_id}/ | Update Abuse Report |
| [**updateVirusFile()**](LogsApi.md#updateVirusFile) | **PUT** /api/v2.1/admin/virus-files/{virus_id}/ | Update Virus File |


## `deleteVirusFile()`

```php
deleteVirusFile($virus_id): object
```

Delete Virus File

Delete a virus file. You can retrieve the `virus_id` by calling the [List Virus Files](/reference/listvirusfiles) endpoint.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Bearer authorization: AccountTokenAuth (use the right token for your request)
$config = SeaTable\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_TOKEN');
$apiInstance = new SeaTable\Client\SysAdmin\LogsApi(
    new GuzzleHttp\Client(),
    $config
);
$virus_id = 56; // int | The ID of the virus file

try {
    $result = $apiInstance->deleteVirusFile($virus_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LogsApi->deleteVirusFile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virus_id** | **int**| The ID of the virus file | |

### Return type

**object**

### Authorization

AccountTokenAuth




## `listAbuseReports()`

```php
listAbuseReports(): object
```

List Abuse Reports

As system administrator, use this API request to list current abuse reports in the system.  The returned `id` param is the ID of each abuse report.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Bearer authorization: AccountTokenAuth (use the right token for your request)
$config = SeaTable\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_TOKEN');
$apiInstance = new SeaTable\Client\SysAdmin\LogsApi(
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listAbuseReports();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LogsApi->listAbuseReports: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**object**

### Authorization

AccountTokenAuth




## `listAuditLogs()`

```php
listAuditLogs($page, $per_page): \SeaTable\Client\SysAdmin\ListAuditLogs200Response
```

List Audit Logs

Fetches audit logs for the system administrator.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Bearer authorization: AccountTokenAuth (use the right token for your request)
$config = SeaTable\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_TOKEN');
$apiInstance = new SeaTable\Client\SysAdmin\LogsApi(
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | The page number you want to start showing the entries. If no value is provided, 1 will be used.
$per_page = 25; // int | The number of results that should be returned. If no value is provided, 25 results will be returned.

try {
    $result = $apiInstance->listAuditLogs($page, $per_page);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LogsApi->listAuditLogs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| The page number you want to start showing the entries. If no value is provided, 1 will be used. | [optional] |
| **per_page** | **int**| The number of results that should be returned. If no value is provided, 25 results will be returned. | [optional] |

### Return type

[**\SeaTable\Client\SysAdmin\ListAuditLogs200Response**](../Model/ListAuditLogs200Response.md)

### Authorization

AccountTokenAuth




## `listEmailLogs()`

```php
listEmailLogs($page, $per_page): object
```

List Email Logs

List the email sending logs in the system. The emails sent via 3rd party email accounts are listed here.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Bearer authorization: AccountTokenAuth (use the right token for your request)
$config = SeaTable\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_TOKEN');
$apiInstance = new SeaTable\Client\SysAdmin\LogsApi(
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | The page number you want to start showing the entries. If no value is provided, 1 will be used.
$per_page = 25; // int | The number of results that should be returned. If no value is provided, 25 results will be returned.

try {
    $result = $apiInstance->listEmailLogs($page, $per_page);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LogsApi->listEmailLogs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| The page number you want to start showing the entries. If no value is provided, 1 will be used. | [optional] |
| **per_page** | **int**| The number of results that should be returned. If no value is provided, 25 results will be returned. | [optional] |

### Return type

**object**

### Authorization

AccountTokenAuth




## `listFileAccessLogs()`

```php
listFileAccessLogs($page, $per_page)
```

List File Access Logs

Returns a list of accessed files.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Bearer authorization: AccountTokenAuth (use the right token for your request)
$config = SeaTable\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_TOKEN');
$apiInstance = new SeaTable\Client\SysAdmin\LogsApi(
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | The page number you want to start showing the entries. If no value is provided, 1 will be used.
$per_page = 25; // int | The number of results that should be returned. If no value is provided, 25 results will be returned.

try {
    $apiInstance->listFileAccessLogs($page, $per_page);
} catch (Exception $e) {
    echo 'Exception when calling LogsApi->listFileAccessLogs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| The page number you want to start showing the entries. If no value is provided, 1 will be used. | [optional] |
| **per_page** | **int**| The number of results that should be returned. If no value is provided, 25 results will be returned. | [optional] |

### Return type

void (empty response body)

### Authorization

AccountTokenAuth




## `listGroupMemberAuditLogs()`

```php
listGroupMemberAuditLogs($page, $per_page): object
```

List Group Member Audit Logs

Retrieves audit logs for changes to group members (either `group_member_add` or `group_member_delete`).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Bearer authorization: AccountTokenAuth (use the right token for your request)
$config = SeaTable\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_TOKEN');
$apiInstance = new SeaTable\Client\SysAdmin\LogsApi(
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | The page number you want to start showing the entries. If no value is provided, 1 will be used.
$per_page = 25; // int | The number of results that should be returned. If no value is provided, 25 results will be returned.

try {
    $result = $apiInstance->listGroupMemberAuditLogs($page, $per_page);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LogsApi->listGroupMemberAuditLogs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| The page number you want to start showing the entries. If no value is provided, 1 will be used. | [optional] |
| **per_page** | **int**| The number of results that should be returned. If no value is provided, 25 results will be returned. | [optional] |

### Return type

**object**

### Authorization

AccountTokenAuth




## `listLoginLogs()`

```php
listLoginLogs($page, $per_page): object
```

List Login Logs

List the logins of all users in the system.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Bearer authorization: AccountTokenAuth (use the right token for your request)
$config = SeaTable\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_TOKEN');
$apiInstance = new SeaTable\Client\SysAdmin\LogsApi(
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | The page number you want to start showing the entries. If no value is provided, 1 will be used.
$per_page = 25; // int | The number of results that should be returned. If no value is provided, 25 results will be returned.

try {
    $result = $apiInstance->listLoginLogs($page, $per_page);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LogsApi->listLoginLogs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| The page number you want to start showing the entries. If no value is provided, 1 will be used. | [optional] |
| **per_page** | **int**| The number of results that should be returned. If no value is provided, 25 results will be returned. | [optional] |

### Return type

**object**

### Authorization

AccountTokenAuth




## `listRegistrationLogs()`

```php
listRegistrationLogs(): object
```

List Registration Logs

List all registration and invitation logs in the system.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Bearer authorization: AccountTokenAuth (use the right token for your request)
$config = SeaTable\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_TOKEN');
$apiInstance = new SeaTable\Client\SysAdmin\LogsApi(
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listRegistrationLogs();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LogsApi->listRegistrationLogs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**object**

### Authorization

AccountTokenAuth




## `listVirusFiles()`

```php
listVirusFiles($page, $per_page, $has_handled)
```

List Virus Files

Returns a list of files that were detected by the virus scanner.  Note: The API returns different fields per object depending on the workspace ownership (group vs. personal workspaces).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Bearer authorization: AccountTokenAuth (use the right token for your request)
$config = SeaTable\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_TOKEN');
$apiInstance = new SeaTable\Client\SysAdmin\LogsApi(
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int | The page number you want to start showing the entries. If no value is provided, 1 will be used.
$per_page = 25; // int | The number of results that should be returned. If no value is provided, 25 results will be returned.
$has_handled = 'has_handled_example'; // string | Filter by handling status. Use `true` for handled, `false` for unhandled, or `null` for all.

try {
    $apiInstance->listVirusFiles($page, $per_page, $has_handled);
} catch (Exception $e) {
    echo 'Exception when calling LogsApi->listVirusFiles: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **page** | **int**| The page number you want to start showing the entries. If no value is provided, 1 will be used. | [optional] |
| **per_page** | **int**| The number of results that should be returned. If no value is provided, 25 results will be returned. | [optional] |
| **has_handled** | **string**| Filter by handling status. Use &#x60;true&#x60; for handled, &#x60;false&#x60; for unhandled, or &#x60;null&#x60; for all. | [optional] |

### Return type

void (empty response body)

### Authorization

AccountTokenAuth




## `updateAbuseReport()`

```php
updateAbuseReport($abuse_report_id, $update_abuse_report_request): \SeaTable\Client\SysAdmin\UpdateAbuseReport200Response
```

Update Abuse Report

As system administrator, use this API request to list current abuse reports in the system. In the request URL, type in the `abuse_report_id` that you got from the call to list abuse reports.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Bearer authorization: AccountTokenAuth (use the right token for your request)
$config = SeaTable\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_TOKEN');
$apiInstance = new SeaTable\Client\SysAdmin\LogsApi(
    new GuzzleHttp\Client(),
    $config
);
$abuse_report_id = 1; // int | The ID of the abuse report.
$update_abuse_report_request = new \SeaTable\Client\SysAdmin\UpdateAbuseReportRequest(); // \SeaTable\Client\SysAdmin\UpdateAbuseReportRequest

try {
    $result = $apiInstance->updateAbuseReport($abuse_report_id, $update_abuse_report_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling LogsApi->updateAbuseReport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **abuse_report_id** | **int**| The ID of the abuse report. | |
| **update_abuse_report_request** | [**\SeaTable\Client\SysAdmin\UpdateAbuseReportRequest**](../Model/UpdateAbuseReportRequest.md)|  | [optional] |

### Return type

[**\SeaTable\Client\SysAdmin\UpdateAbuseReport200Response**](../Model/UpdateAbuseReport200Response.md)

### Authorization

AccountTokenAuth




## `updateVirusFile()`

```php
updateVirusFile($virus_id, $ignore)
```

Update Virus File

Updates the status of a virus file.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Bearer authorization: AccountTokenAuth (use the right token for your request)
$config = SeaTable\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_TOKEN');
$apiInstance = new SeaTable\Client\SysAdmin\LogsApi(
    new GuzzleHttp\Client(),
    $config
);
$virus_id = 56; // int | The ID of the virus file
$ignore = 'ignore_example'; // string

try {
    $apiInstance->updateVirusFile($virus_id, $ignore);
} catch (Exception $e) {
    echo 'Exception when calling LogsApi->updateVirusFile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **virus_id** | **int**| The ID of the virus file | |
| **ignore** | **string**|  | |

### Return type

void (empty response body)

### Authorization

AccountTokenAuth



