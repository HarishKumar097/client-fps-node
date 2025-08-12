# MediaClipResponse

## Example Usage

```typescript
import { MediaClipResponse } from "client-sdk-fps/models";

let value: MediaClipResponse = {
  success: true,
  data: [
    {
      thumbnail:
        "https://images.fastpix.app/66dc7b0b-9dfb-4721-a738-837f89ccbd0a/thumbnail.png",
      id: "b62427ec-07fd-4a89-b3c0-94909aaaa1da",
      sourceMediaId: "fc733e3f-2fba-4c3d-9388-2511dc50d15f",
      workspaceId: "a56a1e42-65ec-4f9d-9fc1-89d24cd59348",
      metadata: {},
      maxResolution: "480p",
      sourceResolution: "480p",
      status: "preparing",
      sourceAccess: false,
      playbackIds: [
        {
          id: "66dc7b0b-9dfb-4721-a738-837f89ccbd0a",
          accessPolicy: "public",
          accessRestrictions: {
            domains: {
              defaultPolicy: "allow",
              allow: [],
              deny: [],
            },
            userAgents: {
              defaultPolicy: "allow",
              allow: [],
              deny: [],
            },
          },
        },
      ],
      tracks: [
        {
          id: "a0dd6283-001a-41eb-91ed-851de81e9714",
          type: "video",
          width: 640,
          height: 360,
          status: "Ready",
          languageCode: "und",
          languageName: "default",
        },
      ],
      isAudioOnly: false,
      subtitleAvailable: false,
      duration: "00:00:20",
      aspectRatio: "16:9",
      createdAt: new Date("2025-03-12T06:17:26.403017Z"),
      updatedAt: new Date("2025-03-12T06:17:41.863577Z"),
    },
  ],
  pagination: {
    totalRecords: 4,
    currentOffset: 1,
    offsetCount: 4,
  },
};
```

## Fields

| Field                                                                          | Type                                                                           | Required                                                                       | Description                                                                    | Example                                                                        |
| ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ |
| `success`                                                                      | *boolean*                                                                      | :heavy_minus_sign:                                                             | N/A                                                                            | true                                                                           |
| `data`                                                                         | [models.MediaClipResponseData](../models/mediaclipresponsedata.md)[]           | :heavy_minus_sign:                                                             | N/A                                                                            |                                                                                |
| `pagination`                                                                   | [models.MediaClipResponsePagination](../models/mediaclipresponsepagination.md) | :heavy_minus_sign:                                                             | N/A                                                                            |                                                                                |