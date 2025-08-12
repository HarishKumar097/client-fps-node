# DRMConfigurations
(*drmConfigurations*)

## Overview

### Available Operations

* [getDrmConfiguration](#getdrmconfiguration) - Get list of DRM configuration IDs
* [getDrmConfigurationById](#getdrmconfigurationbyid) - Get DRM configuration by ID

## getDrmConfiguration


This endpoint retrieves the DRM configuration (DRM ID) associated with a workspace. It returns a list of DRM configurations, identified by a unique DRM ID, which is used for creating DRM encrypted asset.

**How it works:**
1. Make a GET request to this endpoint.  
2. Optionally use the `offset` and `limit` query parameters to paginate through the list of DRM configurations.  
3. The response includes a list of DRM IDs and pagination metadata.

**Example:**  
A media service provider may retrieve DRM configuration for a workspace to create DRM content.

Related guide: <a href="https://docs.fastpix.io/docs/secure-playback-with-drm">Manage DRM configuration</a>


### Example Usage

<!-- UsageSnippet language="typescript" operationID="getDrmConfiguration" method="get" path="/on-demand/drm-configurations" -->
```typescript
import { ClientSDKFps } from "client-sdk-fps";

const clientSDKFps = new ClientSDKFps({
  security: {
    username: "",
    password: "",
  },
});

async function run() {
  const result = await clientSDKFps.drmConfigurations.getDrmConfiguration({});

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ClientSDKFpsCore } from "client-sdk-fps/core.js";
import { drmConfigurationsGetDRMConfiguration } from "client-sdk-fps/funcs/drmConfigurationsGetDRMConfiguration.js";

// Use `ClientSDKFpsCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const clientSDKFps = new ClientSDKFpsCore({
  security: {
    username: "",
    password: "",
  },
});

async function run() {
  const res = await drmConfigurationsGetDRMConfiguration(clientSDKFps, {});
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("drmConfigurationsGetDRMConfiguration failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetDrmConfigurationRequest](../../models/operations/getdrmconfigurationrequest.md)                                                                                 | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetDrmConfigurationResponse](../../models/operations/getdrmconfigurationresponse.md)\>**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| errors.BadRequestError          | 400                             | application/json                |
| errors.InvalidPermissionError   | 401                             | application/json                |
| errors.ForbiddenError           | 403                             | application/json                |
| errors.ValidationErrorResponse  | 422                             | application/json                |
| errors.ClientSDKFpsDefaultError | 4XX, 5XX                        | \*/\*                           |

## getDrmConfigurationById


This endpoint retrieves a DRM configuration ID. It is used to fetch the DRM-related ID for a workspace, typically required when validating or applying DRM policies to video assets.

**How it works:**
1. Make a GET request to this endpoint, replacing `{drmConfigurationId}` with the UUID of the DRM configuration.  
2. The response will contain the associated DRM configuration ID.

Related guide: <a href="https://docs.fastpix.io/docs/secure-playback-with-drm">Manage DRM configuration</a>


### Example Usage

<!-- UsageSnippet language="typescript" operationID="getDrmConfigurationById" method="get" path="/on-demand/drm-configurations/{drmConfigurationId}" -->
```typescript
import { ClientSDKFps } from "client-sdk-fps";

const clientSDKFps = new ClientSDKFps({
  security: {
    username: "",
    password: "",
  },
});

async function run() {
  const result = await clientSDKFps.drmConfigurations.getDrmConfigurationById({
    drmConfigurationId: "4fa85f64-5717-4562-b3fc-2c963f66afa6",
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { ClientSDKFpsCore } from "client-sdk-fps/core.js";
import { drmConfigurationsGetDRMConfigurationById } from "client-sdk-fps/funcs/drmConfigurationsGetDRMConfigurationById.js";

// Use `ClientSDKFpsCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const clientSDKFps = new ClientSDKFpsCore({
  security: {
    username: "",
    password: "",
  },
});

async function run() {
  const res = await drmConfigurationsGetDRMConfigurationById(clientSDKFps, {
    drmConfigurationId: "4fa85f64-5717-4562-b3fc-2c963f66afa6",
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("drmConfigurationsGetDRMConfigurationById failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetDrmConfigurationByIdRequest](../../models/operations/getdrmconfigurationbyidrequest.md)                                                                         | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetDrmConfigurationByIdResponse](../../models/operations/getdrmconfigurationbyidresponse.md)\>**

### Errors

| Error Type                      | Status Code                     | Content Type                    |
| ------------------------------- | ------------------------------- | ------------------------------- |
| errors.BadRequestError          | 400                             | application/json                |
| errors.InvalidPermissionError   | 401                             | application/json                |
| errors.ForbiddenError           | 403                             | application/json                |
| errors.MediaNotFoundError       | 404                             | application/json                |
| errors.ValidationErrorResponse  | 422                             | application/json                |
| errors.ClientSDKFpsDefaultError | 4XX, 5XX                        | \*/\*                           |