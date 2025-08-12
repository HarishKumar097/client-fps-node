# client-sdk-fps

Developer-friendly & type-safe Typescript SDK specifically catered to leverage *client-sdk-fps* API.

<div align="left">
    <a href="https://www.speakeasy.com/?utm_source=client-sdk-fps&utm_campaign=typescript"><img src="https://custom-icon-badges.demolab.com/badge/-Built%20By%20Speakeasy-212015?style=for-the-badge&logoColor=FBE331&logo=speakeasy&labelColor=545454" /></a>
    <a href="https://opensource.org/licenses/MIT">
        <img src="https://img.shields.io/badge/License-MIT-blue.svg" style="width: 100px; height: 28px;" />
    </a>
</div>


<br /><br />
> [!IMPORTANT]
> This SDK is not yet ready for production use. To complete setup please follow the steps outlined in your [workspace](https://app.speakeasy.com/org/fps/language-sdk). Delete this section before > publishing to a package manager.

<!-- Start Summary [summary] -->
## Summary

VIDEO ON DEMAND API: Media APIs provides a set of API endpoints that enable developers to manage video and audio content on the FastPix platform. These endpoints are designed for creating, retrieving, updating, and deleting media files, as well as handling metadata and playback settings. This functionality is crucial for any video-centric product or application that serves video on demand (VOD) or audio on demand (AOD) content, allowing developers to programmatically manage their media library.

#### How media APIs work 


These endpoints allow developers to automate the process of uploading media, managing playback permissions, and customizing the user experience. With the ability to create media from URLs, upload videos directly from devices, add audio or subtitle tracks, and manage playback IDs, developers can build scalable and flexible VOD solutions. The Media APIs ensure that content is easily accessible, customizable, and ready for distribution to users.
#### Use case scenarios

**Building a video-on-demand platform:** Developers can use these APIs to manage video libraries for streaming services, allowing users to watch content on demand. 

**Media management for e-learning platforms:** Instructors can upload lecture videos, update content metadata, and control playback settings for students using these endpoints. 

**Adding multiple language tracks to videos:** 
  Developers can append additional audio or subtitle tracks to media for a global audience, providing a personalized viewing experience.
<!-- End Summary [summary] -->

<!-- Start Table of Contents [toc] -->
## Table of Contents
<!-- $toc-max-depth=2 -->
* [client-sdk-fps](#client-sdk-fps)
  * [SDK Installation](#sdk-installation)
  * [Requirements](#requirements)
  * [SDK Example Usage](#sdk-example-usage)
  * [Authentication](#authentication)
  * [Available Resources and Operations](#available-resources-and-operations)
  * [Standalone functions](#standalone-functions)
  * [Retries](#retries)
  * [Error Handling](#error-handling)
  * [Server Selection](#server-selection)
  * [Custom HTTP Client](#custom-http-client)
  * [Debugging](#debugging)
* [Development](#development)
  * [Maturity](#maturity)
  * [Contributions](#contributions)

<!-- End Table of Contents [toc] -->

<!-- Start SDK Installation [installation] -->
## SDK Installation

> [!TIP]
> To finish publishing your SDK to npm and others you must [run your first generation action](https://www.speakeasy.com/docs/github-setup#step-by-step-guide).


The SDK can be installed with either [npm](https://www.npmjs.com/), [pnpm](https://pnpm.io/), [bun](https://bun.sh/) or [yarn](https://classic.yarnpkg.com/en/) package managers.

### NPM

```bash
npm add <UNSET>
```

### PNPM

```bash
pnpm add <UNSET>
```

### Bun

```bash
bun add <UNSET>
```

### Yarn

```bash
yarn add <UNSET> zod

# Note that Yarn does not install peer dependencies automatically. You will need
# to install zod as shown above.
```

> [!NOTE]
> This package is published with CommonJS and ES Modules (ESM) support.
<!-- End SDK Installation [installation] -->

<!-- Start Requirements [requirements] -->
## Requirements

For supported JavaScript runtimes, please consult [RUNTIMES.md](RUNTIMES.md).
<!-- End Requirements [requirements] -->

<!-- Start SDK Example Usage [usage] -->
## SDK Example Usage

### Example

```typescript
import { ClientSDKFps } from "client-sdk-fps";

const clientSDKFps = new ClientSDKFps({
  security: {
    username: "",
    password: "",
  },
});

async function run() {
  const result = await clientSDKFps.inputVideo.createMedia({
    inputs: [
      {
        type: "video",
        url: "https://static.fastpix.io/sample.mp4",
      },
    ],
    metadata: {},
    accessPolicy: "public",
  });

  console.log(result);
}

run();

```
<!-- End SDK Example Usage [usage] -->

<!-- Start Authentication [security] -->
## Authentication

### Per-Client Security Schemes

This SDK supports the following security scheme globally:

| Name                      | Type | Scheme     | Environment Variable                                |
| ------------------------- | ---- | ---------- | --------------------------------------------------- |
| `username`<br/>`password` | http | HTTP Basic | `CLIENTSDKFPS_USERNAME`<br/>`CLIENTSDKFPS_PASSWORD` |

You can set the security parameters through the `security` optional parameter when initializing the SDK client instance. For example:
```typescript
import { ClientSDKFps } from "client-sdk-fps";

const clientSDKFps = new ClientSDKFps({
  security: {
    username: "",
    password: "",
  },
});

async function run() {
  const result = await clientSDKFps.inputVideo.createMedia({
    inputs: [
      {
        type: "video",
        url: "https://static.fastpix.io/sample.mp4",
      },
    ],
    metadata: {},
    accessPolicy: "public",
  });

  console.log(result);
}

run();

```
<!-- End Authentication [security] -->

<!-- Start Available Resources and Operations [operations] -->
## Available Resources and Operations

<details open>
<summary>Available methods</summary>


### [drmConfigurations](docs/sdks/drmconfigurations/README.md)

* [getDrmConfiguration](docs/sdks/drmconfigurations/README.md#getdrmconfiguration) - Get list of DRM configuration IDs
* [getDrmConfigurationById](docs/sdks/drmconfigurations/README.md#getdrmconfigurationbyid) - Get DRM configuration by ID

### [inputVideo](docs/sdks/inputvideo/README.md)

* [createMedia](docs/sdks/inputvideo/README.md#createmedia) - Create media from URL
* [directUploadVideoMedia](docs/sdks/inputvideo/README.md#directuploadvideomedia) - Upload media from device

### [inVideoAIFeatures](docs/sdks/invideoaifeatures/README.md)

* [updateMediaSummary](docs/sdks/invideoaifeatures/README.md#updatemediasummary) - Generate video summary
* [updateMediaChapters](docs/sdks/invideoaifeatures/README.md#updatemediachapters) - Generate video chapters
* [updateMediaNamedEntities](docs/sdks/invideoaifeatures/README.md#updatemedianamedentities) - Generate named entities
* [updateMediaModeration](docs/sdks/invideoaifeatures/README.md#updatemediamoderation) - Enable video moderation

### [manageVideos](docs/sdks/managevideos/README.md)

* [listMedia](docs/sdks/managevideos/README.md#listmedia) - Get list of all media
* [listLiveClips](docs/sdks/managevideos/README.md#listliveclips) - Get all clips of a live stream
* [getMedia](docs/sdks/managevideos/README.md#getmedia) - Get a media by ID
* [updatedMedia](docs/sdks/managevideos/README.md#updatedmedia) - Update a media by ID
* [deleteMedia](docs/sdks/managevideos/README.md#deletemedia) - Delete a media by ID
* [addMediaTrack](docs/sdks/managevideos/README.md#addmediatrack) - Add audio / subtitle track
* [cancelUpload](docs/sdks/managevideos/README.md#cancelupload) - Cancel ongoing upload
* [updateMediaTrack](docs/sdks/managevideos/README.md#updatemediatrack) - Update audio / subtitle track
* [deleteMediaTrack](docs/sdks/managevideos/README.md#deletemediatrack) - Delete audio / subtitle track
* [generateSubtitleTrack](docs/sdks/managevideos/README.md#generatesubtitletrack) - Generate track subtitle
* [updatedSourceAccess](docs/sdks/managevideos/README.md#updatedsourceaccess) - Update the source access of a media by ID
* [updatedMp4Support](docs/sdks/managevideos/README.md#updatedmp4support) - Update the mp4Support of a media by ID
* [retrieveMediaInputInfo](docs/sdks/managevideos/README.md#retrievemediainputinfo) - Get info of media inputs
* [listUploads](docs/sdks/managevideos/README.md#listuploads) - Get all unused upload URLs
* [getMediaClips](docs/sdks/managevideos/README.md#getmediaclips) - Get all clips of a media

### [playback](docs/sdks/playback/README.md)

* [createMediaPlaybackId](docs/sdks/playback/README.md#createmediaplaybackid) - Create a playback ID
* [deleteMediaPlaybackId](docs/sdks/playback/README.md#deletemediaplaybackid) - Delete a playback ID
* [getPlaybackId](docs/sdks/playback/README.md#getplaybackid) - Get a playback ID

### [playlist](docs/sdks/playlist/README.md)

* [createAPlaylist](docs/sdks/playlist/README.md#createaplaylist) - Create a new playlist
* [getAllPlaylists](docs/sdks/playlist/README.md#getallplaylists) - Get all playlists
* [getPlaylistById](docs/sdks/playlist/README.md#getplaylistbyid) - Get a playlist by ID
* [updateAPlaylist](docs/sdks/playlist/README.md#updateaplaylist) - Update a playlist by ID
* [deleteAPlaylist](docs/sdks/playlist/README.md#deleteaplaylist) - Delete a playlist by ID
* [addMediaToPlaylist](docs/sdks/playlist/README.md#addmediatoplaylist) - Add media to a playlist by ID
* [changeMediaOrderInPlaylist](docs/sdks/playlist/README.md#changemediaorderinplaylist) - Change media order in a playlist by ID
* [deleteMediaFromPlaylist](docs/sdks/playlist/README.md#deletemediafromplaylist) - Delete media in a playlist by ID

</details>
<!-- End Available Resources and Operations [operations] -->

<!-- Start Standalone functions [standalone-funcs] -->
## Standalone functions

All the methods listed above are available as standalone functions. These
functions are ideal for use in applications running in the browser, serverless
runtimes or other environments where application bundle size is a primary
concern. When using a bundler to build your application, all unused
functionality will be either excluded from the final bundle or tree-shaken away.

To read more about standalone functions, check [FUNCTIONS.md](./FUNCTIONS.md).

<details>

<summary>Available standalone functions</summary>

- [`drmConfigurationsGetDRMConfiguration`](docs/sdks/drmconfigurations/README.md#getdrmconfiguration) - Get list of DRM configuration IDs
- [`drmConfigurationsGetDRMConfigurationById`](docs/sdks/drmconfigurations/README.md#getdrmconfigurationbyid) - Get DRM configuration by ID
- [`inputVideoCreateMedia`](docs/sdks/inputvideo/README.md#createmedia) - Create media from URL
- [`inputVideoDirectUploadVideoMedia`](docs/sdks/inputvideo/README.md#directuploadvideomedia) - Upload media from device
- [`inVideoAIFeaturesUpdateMediaChapters`](docs/sdks/invideoaifeatures/README.md#updatemediachapters) - Generate video chapters
- [`inVideoAIFeaturesUpdateMediaModeration`](docs/sdks/invideoaifeatures/README.md#updatemediamoderation) - Enable video moderation
- [`inVideoAIFeaturesUpdateMediaNamedEntities`](docs/sdks/invideoaifeatures/README.md#updatemedianamedentities) - Generate named entities
- [`inVideoAIFeaturesUpdateMediaSummary`](docs/sdks/invideoaifeatures/README.md#updatemediasummary) - Generate video summary
- [`manageVideosAddMediaTrack`](docs/sdks/managevideos/README.md#addmediatrack) - Add audio / subtitle track
- [`manageVideosCancelUpload`](docs/sdks/managevideos/README.md#cancelupload) - Cancel ongoing upload
- [`manageVideosDeleteMedia`](docs/sdks/managevideos/README.md#deletemedia) - Delete a media by ID
- [`manageVideosDeleteMediaTrack`](docs/sdks/managevideos/README.md#deletemediatrack) - Delete audio / subtitle track
- [`manageVideosGenerateSubtitleTrack`](docs/sdks/managevideos/README.md#generatesubtitletrack) - Generate track subtitle
- [`manageVideosGetMedia`](docs/sdks/managevideos/README.md#getmedia) - Get a media by ID
- [`manageVideosGetMediaClips`](docs/sdks/managevideos/README.md#getmediaclips) - Get all clips of a media
- [`manageVideosListLiveClips`](docs/sdks/managevideos/README.md#listliveclips) - Get all clips of a live stream
- [`manageVideosListMedia`](docs/sdks/managevideos/README.md#listmedia) - Get list of all media
- [`manageVideosListUploads`](docs/sdks/managevideos/README.md#listuploads) - Get all unused upload URLs
- [`manageVideosRetrieveMediaInputInfo`](docs/sdks/managevideos/README.md#retrievemediainputinfo) - Get info of media inputs
- [`manageVideosUpdatedMedia`](docs/sdks/managevideos/README.md#updatedmedia) - Update a media by ID
- [`manageVideosUpdatedMp4Support`](docs/sdks/managevideos/README.md#updatedmp4support) - Update the mp4Support of a media by ID
- [`manageVideosUpdatedSourceAccess`](docs/sdks/managevideos/README.md#updatedsourceaccess) - Update the source access of a media by ID
- [`manageVideosUpdateMediaTrack`](docs/sdks/managevideos/README.md#updatemediatrack) - Update audio / subtitle track
- [`playbackCreateMediaPlaybackId`](docs/sdks/playback/README.md#createmediaplaybackid) - Create a playback ID
- [`playbackDeleteMediaPlaybackId`](docs/sdks/playback/README.md#deletemediaplaybackid) - Delete a playback ID
- [`playbackGetPlaybackId`](docs/sdks/playback/README.md#getplaybackid) - Get a playback ID
- [`playlistAddMediaToPlaylist`](docs/sdks/playlist/README.md#addmediatoplaylist) - Add media to a playlist by ID
- [`playlistChangeMediaOrderInPlaylist`](docs/sdks/playlist/README.md#changemediaorderinplaylist) - Change media order in a playlist by ID
- [`playlistCreateAPlaylist`](docs/sdks/playlist/README.md#createaplaylist) - Create a new playlist
- [`playlistDeleteAPlaylist`](docs/sdks/playlist/README.md#deleteaplaylist) - Delete a playlist by ID
- [`playlistDeleteMediaFromPlaylist`](docs/sdks/playlist/README.md#deletemediafromplaylist) - Delete media in a playlist by ID
- [`playlistGetAllPlaylists`](docs/sdks/playlist/README.md#getallplaylists) - Get all playlists
- [`playlistGetPlaylistById`](docs/sdks/playlist/README.md#getplaylistbyid) - Get a playlist by ID
- [`playlistUpdateAPlaylist`](docs/sdks/playlist/README.md#updateaplaylist) - Update a playlist by ID

</details>
<!-- End Standalone functions [standalone-funcs] -->

<!-- Start Retries [retries] -->
## Retries

Some of the endpoints in this SDK support retries.  If you use the SDK without any configuration, it will fall back to the default retry strategy provided by the API.  However, the default retry strategy can be overridden on a per-operation basis, or across the entire SDK.

To change the default retry strategy for a single API call, simply provide a retryConfig object to the call:
```typescript
import { ClientSDKFps } from "client-sdk-fps";

const clientSDKFps = new ClientSDKFps({
  security: {
    username: "",
    password: "",
  },
});

async function run() {
  const result = await clientSDKFps.inputVideo.createMedia({
    inputs: [
      {
        type: "video",
        url: "https://static.fastpix.io/sample.mp4",
      },
    ],
    metadata: {},
    accessPolicy: "public",
  }, {
    retries: {
      strategy: "backoff",
      backoff: {
        initialInterval: 1,
        maxInterval: 50,
        exponent: 1.1,
        maxElapsedTime: 100,
      },
      retryConnectionErrors: false,
    },
  });

  console.log(result);
}

run();

```

If you'd like to override the default retry strategy for all operations that support retries, you can provide a retryConfig at SDK initialization:
```typescript
import { ClientSDKFps } from "client-sdk-fps";

const clientSDKFps = new ClientSDKFps({
  retryConfig: {
    strategy: "backoff",
    backoff: {
      initialInterval: 1,
      maxInterval: 50,
      exponent: 1.1,
      maxElapsedTime: 100,
    },
    retryConnectionErrors: false,
  },
  security: {
    username: "",
    password: "",
  },
});

async function run() {
  const result = await clientSDKFps.inputVideo.createMedia({
    inputs: [
      {
        type: "video",
        url: "https://static.fastpix.io/sample.mp4",
      },
    ],
    metadata: {},
    accessPolicy: "public",
  });

  console.log(result);
}

run();

```
<!-- End Retries [retries] -->

<!-- Start Error Handling [errors] -->
## Error Handling

[`ClientSDKFpsError`](./src/models/errors/clientsdkfpserror.ts) is the base class for all HTTP error responses. It has the following properties:

| Property            | Type       | Description                                                                             |
| ------------------- | ---------- | --------------------------------------------------------------------------------------- |
| `error.message`     | `string`   | Error message                                                                           |
| `error.statusCode`  | `number`   | HTTP response status code eg `404`                                                      |
| `error.headers`     | `Headers`  | HTTP response headers                                                                   |
| `error.body`        | `string`   | HTTP body. Can be empty string if no body is returned.                                  |
| `error.rawResponse` | `Response` | Raw HTTP response                                                                       |
| `error.data$`       |            | Optional. Some errors may contain structured data. [See Error Classes](#error-classes). |

### Example
```typescript
import { ClientSDKFps } from "client-sdk-fps";
import * as errors from "client-sdk-fps/models/errors";

const clientSDKFps = new ClientSDKFps({
  security: {
    username: "",
    password: "",
  },
});

async function run() {
  try {
    const result = await clientSDKFps.inputVideo.createMedia({
      inputs: [
        {
          type: "video",
          url: "https://static.fastpix.io/sample.mp4",
        },
      ],
      metadata: {},
      accessPolicy: "public",
    });

    console.log(result);
  } catch (error) {
    // The base class for HTTP error responses
    if (error instanceof errors.ClientSDKFpsError) {
      console.log(error.message);
      console.log(error.statusCode);
      console.log(error.body);
      console.log(error.headers);

      // Depending on the method different errors may be thrown
      if (error instanceof errors.BadRequestError) {
        console.log(error.data$.success); // boolean
        console.log(error.data$.error); // models.BadRequestError
      }
    }
  }
}

run();

```

### Error Classes
**Primary errors:**
* [`ClientSDKFpsError`](./src/models/errors/clientsdkfpserror.ts): The base class for HTTP error responses.
  * [`InvalidPermissionError`](./src/models/errors/invalidpermissionerror.ts): *

<details><summary>Less common errors (18)</summary>

<br />

**Network errors:**
* [`ConnectionError`](./src/models/errors/httpclienterrors.ts): HTTP client was unable to make a request to a server.
* [`RequestTimeoutError`](./src/models/errors/httpclienterrors.ts): HTTP request timed out due to an AbortSignal signal.
* [`RequestAbortedError`](./src/models/errors/httpclienterrors.ts): HTTP request was aborted by the client.
* [`InvalidRequestError`](./src/models/errors/httpclienterrors.ts): Any input used to create a request is invalid.
* [`UnexpectedClientError`](./src/models/errors/httpclienterrors.ts): Unrecognised or unexpected error.


**Inherit from [`ClientSDKFpsError`](./src/models/errors/clientsdkfpserror.ts)**:
* [`ValidationErrorResponse`](./src/models/errors/validationerrorresponse.ts): Status code `422`. Applicable to 27 of 34 methods.*
* [`ForbiddenError`](./src/models/errors/forbiddenerror.ts): Status code `403`. Applicable to 26 of 34 methods.*
* [`MediaNotFoundError`](./src/models/errors/medianotfounderror.ts): Status code `404`. Applicable to 17 of 34 methods.*
* [`UnauthorizedError`](./src/models/errors/unauthorizederror.ts): Unauthorized. Status code `401`. Applicable to 8 of 34 methods.*
* [`InvalidPlaylistIdResponseError`](./src/models/errors/invalidplaylistidresponseerror.ts): Payload Validation Failed. Status code `422`. Applicable to 6 of 34 methods.*
* [`BadRequestError`](./src/models/errors/badrequesterror.ts): Bad Request. Status code `400`. Applicable to 5 of 34 methods.*
* [`NotFoundError`](./src/models/errors/notfounderror.ts): Playlist not found. Status code `404`. Applicable to 5 of 34 methods.*
* [`TrackDuplicateRequestError`](./src/models/errors/trackduplicaterequesterror.ts): Duplicate language name. Status code `400`. Applicable to 3 of 34 methods.*
* [`MediaOrPlaybackNotFoundError`](./src/models/errors/mediaorplaybacknotfounderror.ts): Status code `404`. Applicable to 2 of 34 methods.*
* [`DuplicateMp4SupportError`](./src/models/errors/duplicatemp4supporterror.ts): Mp4Support value already exists. Status code `400`. Applicable to 1 of 34 methods.*
* [`MediaClipNotFoundError`](./src/models/errors/mediaclipnotfounderror.ts): media workspace relation not found. Status code `404`. Applicable to 1 of 34 methods.*
* [`DuplicateReferenceIdErrorResponse`](./src/models/errors/duplicatereferenceiderrorresponse.ts): Displays the result of the request. Status code `409`. Applicable to 1 of 34 methods.*
* [`ResponseValidationError`](./src/models/errors/responsevalidationerror.ts): Type mismatch between the data returned from the server and the structure expected by the SDK. See `error.rawValue` for the raw value and `error.pretty()` for a nicely formatted multi-line string.

</details>

\* Check [the method documentation](#available-resources-and-operations) to see if the error is applicable.
<!-- End Error Handling [errors] -->

<!-- Start Server Selection [server] -->
## Server Selection

### Override Server URL Per-Client

The default server can be overridden globally by passing a URL to the `serverURL: string` optional parameter when initializing the SDK client instance. For example:
```typescript
import { ClientSDKFps } from "client-sdk-fps";

const clientSDKFps = new ClientSDKFps({
  serverURL: "https://api.fastpix.io/v1/",
  security: {
    username: "",
    password: "",
  },
});

async function run() {
  const result = await clientSDKFps.inputVideo.createMedia({
    inputs: [
      {
        type: "video",
        url: "https://static.fastpix.io/sample.mp4",
      },
    ],
    metadata: {},
    accessPolicy: "public",
  });

  console.log(result);
}

run();

```
<!-- End Server Selection [server] -->

<!-- Start Custom HTTP Client [http-client] -->
## Custom HTTP Client

The TypeScript SDK makes API calls using an `HTTPClient` that wraps the native
[Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API). This
client is a thin wrapper around `fetch` and provides the ability to attach hooks
around the request lifecycle that can be used to modify the request or handle
errors and response.

The `HTTPClient` constructor takes an optional `fetcher` argument that can be
used to integrate a third-party HTTP client or when writing tests to mock out
the HTTP client and feed in fixtures.

The following example shows how to use the `"beforeRequest"` hook to to add a
custom header and a timeout to requests and how to use the `"requestError"` hook
to log errors:

```typescript
import { ClientSDKFps } from "client-sdk-fps";
import { HTTPClient } from "client-sdk-fps/lib/http";

const httpClient = new HTTPClient({
  // fetcher takes a function that has the same signature as native `fetch`.
  fetcher: (request) => {
    return fetch(request);
  }
});

httpClient.addHook("beforeRequest", (request) => {
  const nextRequest = new Request(request, {
    signal: request.signal || AbortSignal.timeout(5000)
  });

  nextRequest.headers.set("x-custom-header", "custom value");

  return nextRequest;
});

httpClient.addHook("requestError", (error, request) => {
  console.group("Request Error");
  console.log("Reason:", `${error}`);
  console.log("Endpoint:", `${request.method} ${request.url}`);
  console.groupEnd();
});

const sdk = new ClientSDKFps({ httpClient });
```
<!-- End Custom HTTP Client [http-client] -->

<!-- Start Debugging [debug] -->
## Debugging

You can setup your SDK to emit debug logs for SDK requests and responses.

You can pass a logger that matches `console`'s interface as an SDK option.

> [!WARNING]
> Beware that debug logging will reveal secrets, like API tokens in headers, in log messages printed to a console or files. It's recommended to use this feature only during local development and not in production.

```typescript
import { ClientSDKFps } from "client-sdk-fps";

const sdk = new ClientSDKFps({ debugLogger: console });
```

You can also enable a default debug logger by setting an environment variable `CLIENTSDKFPS_DEBUG` to true.
<!-- End Debugging [debug] -->

<!-- Placeholder for Future Speakeasy SDK Sections -->

# Development

## Maturity

This SDK is in beta, and there may be breaking changes between versions without a major version update. Therefore, we recommend pinning usage
to a specific package version. This way, you can install the same version each time without breaking changes unless you are intentionally
looking for the latest version.

## Contributions

While we value open-source contributions to this SDK, this library is generated programmatically. Any manual changes added to internal files will be overwritten on the next generation. 
We look forward to hearing your feedback. Feel free to open a PR or an issue with a proof of concept and we'll do our best to include it in a future release. 

### SDK Created by [Speakeasy](https://www.speakeasy.com/?utm_source=client-sdk-fps&utm_campaign=typescript)
