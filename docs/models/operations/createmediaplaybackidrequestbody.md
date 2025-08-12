# CreateMediaPlaybackIdRequestBody

Request body for creating playback id for an media

## Example Usage

```typescript
import { CreateMediaPlaybackIdRequestBody } from "client-sdk-fps/models/operations";

let value: CreateMediaPlaybackIdRequestBody = {
  accessPolicy: "public",
  accessRestrictions: {
    domains: {
      allow: [
        "example.com",
        "trustedsite.org",
      ],
      deny: [
        "malicioussite.io",
        "spamdomain.net",
      ],
    },
    userAgents: {
      allow: [
        "Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/114.0.0.0 Mobile Safari/537.36",
        "curl/7.68.0",
      ],
      deny: [
        "Mozilla/5.0 (Linux; Android 10; K) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/114.0.0.0 Safari/537.36",
        "PostmanRuntime/7.29.0",
      ],
    },
  },
  drmConfigurationId: "123e4567-e89b-12d3-a456-426614174000",
  resolution: "1080p",
};
```

## Fields

| Field                                                                                                                    | Type                                                                                                                     | Required                                                                                                                 | Description                                                                                                              | Example                                                                                                                  |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `accessPolicy`                                                                                                           | [operations.CreateMediaPlaybackIdAccessPolicy](../../models/operations/createmediaplaybackidaccesspolicy.md)             | :heavy_check_mark:                                                                                                       | Determines if access to the streamed content is kept private or available to all.                                        | public                                                                                                                   |
| `accessRestrictions`                                                                                                     | [operations.CreateMediaPlaybackIdAccessRestrictions](../../models/operations/createmediaplaybackidaccessrestrictions.md) | :heavy_minus_sign:                                                                                                       | N/A                                                                                                                      |                                                                                                                          |
| `drmConfigurationId`                                                                                                     | *string*                                                                                                                 | :heavy_minus_sign:                                                                                                       | DRM configuration ID (required if accessPolicy is 'drm')                                                                 | 123e4567-e89b-12d3-a456-426614174000                                                                                     |
| `resolution`                                                                                                             | [operations.Resolution](../../models/operations/resolution.md)                                                           | :heavy_minus_sign:                                                                                                       | The maximum resolution for the playback ID.                                                                              | 1080p                                                                                                                    |