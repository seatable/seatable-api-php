# SeaTable\Client\SnapshotsApi

Manage base snapshots

All URIs are relative to https://cloud.seatable.io, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**getBigDataStatus()**](SnapshotsApi.md#getBigDataStatus) | **GET** /api/v2.1/workspace/{workspace_id}/dtable/{base_name}/big-data-state/ | Get Big Data Status |
| [**listBigDataBackups()**](SnapshotsApi.md#listBigDataBackups) | **GET** /api/v2.1/workspace/{workspace_id}/dtable/{base_name}/archive-backups/ | List Big Data Backups |
| [**listSnapshots()**](SnapshotsApi.md#listSnapshots) | **GET** /api/v2.1/workspace/{workspace_id}/dtable/{base_name}/snapshots/ | List Snapshots |
| [**restoreSnapshot()**](SnapshotsApi.md#restoreSnapshot) | **POST** /api/v2.1/workspace/{workspace_id}/dtable/{base_name}/snapshots/{commit_id}/restore/ | Restore Snapshot |


## `getBigDataStatus()`

```php
getBigDataStatus($workspace_id, $base_name): object
```

Get Big Data Status

Verifies if Big Data is activated in the base.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Bearer authorization: AccountTokenAuth (use the right token for your request)
$config = SeaTable\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_TOKEN');
$apiInstance = new SeaTable\Client\User\SnapshotsApi(
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 127; // int | id of your workspace.
$base_name = My Projects; // string | name of your base.

try {
    $result = $apiInstance->getBigDataStatus($workspace_id, $base_name);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SnapshotsApi->getBigDataStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **int**| id of your workspace. | |
| **base_name** | **string**| name of your base. | |

### Return type

**object**

### Authorization

AccountTokenAuth




## `listBigDataBackups()`

```php
listBigDataBackups($workspace_id, $base_name): object
```

List Big Data Backups

List all available big data backups.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Bearer authorization: AccountTokenAuth (use the right token for your request)
$config = SeaTable\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_TOKEN');
$apiInstance = new SeaTable\Client\User\SnapshotsApi(
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 127; // int | id of your workspace.
$base_name = My Projects; // string | name of your base.

try {
    $result = $apiInstance->listBigDataBackups($workspace_id, $base_name);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SnapshotsApi->listBigDataBackups: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **int**| id of your workspace. | |
| **base_name** | **string**| name of your base. | |

### Return type

**object**

### Authorization

AccountTokenAuth




## `listSnapshots()`

```php
listSnapshots($workspace_id, $base_name, $page, $per_page): object
```

List Snapshots

List all the snapshots currently available in a base. The snapshots are saved as `.dtable` files, and therefore returned as a base name with this suffix. The `commit_id` is the ID of the snapshot, and the `ctime` is the time of creation.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Bearer authorization: AccountTokenAuth (use the right token for your request)
$config = SeaTable\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_TOKEN');
$apiInstance = new SeaTable\Client\User\SnapshotsApi(
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 127; // int | id of your workspace.
$base_name = My Projects; // string | name of your base.
$page = 1; // int | Page number of results to return. Default is 1.
$per_page = 2; // int | Number of results per page.

try {
    $result = $apiInstance->listSnapshots($workspace_id, $base_name, $page, $per_page);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SnapshotsApi->listSnapshots: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **int**| id of your workspace. | |
| **base_name** | **string**| name of your base. | |
| **page** | **int**| Page number of results to return. Default is 1. | [optional] |
| **per_page** | **int**| Number of results per page. | [optional] |

### Return type

**object**

### Authorization

AccountTokenAuth




## `restoreSnapshot()`

```php
restoreSnapshot($workspace_id, $base_name, $commit_id, $snapshot_name): object
```

Restore Snapshot

Restore a snapshot and save it as a new base besides the existing base.   The `commit_id` is the ID of the snapshot to be restored. This can be retrieved with the call [List Snapshots](/reference/listsnapshots).  You can give the restored base a new name by defining the value of the `snapshot_name` param. If left blank, SeaTable gives the restored base a default name which is a combination of the original base name and \"(restored)\" or similar.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');

// Configure Bearer authorization: AccountTokenAuth (use the right token for your request)
$config = SeaTable\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_TOKEN');
$apiInstance = new SeaTable\Client\User\SnapshotsApi(
    new GuzzleHttp\Client(),
    $config
);
$workspace_id = 127; // int | id of your workspace.
$base_name = My Projects; // string | name of your base.
$commit_id = 7ee107a4eadb9561e8ce7699494939015f0d101b; // string | The commit ID for a base snapshot.
$snapshot_name = 'snapshot_name_example'; // string | The name of the restored base. Optional. If left blank, a default name will be given.

try {
    $result = $apiInstance->restoreSnapshot($workspace_id, $base_name, $commit_id, $snapshot_name);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SnapshotsApi->restoreSnapshot: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **workspace_id** | **int**| id of your workspace. | |
| **base_name** | **string**| name of your base. | |
| **commit_id** | **string**| The commit ID for a base snapshot. | |
| **snapshot_name** | **string**| The name of the restored base. Optional. If left blank, a default name will be given. | [optional] |

### Return type

**object**

### Authorization

AccountTokenAuth



