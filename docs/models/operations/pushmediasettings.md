# PushMediaSettings

Configuration settings for media upload.

## Example Usage

```typescript
import { PushMediaSettings } from "client-sdk-fps/models/operations";

let value: PushMediaSettings = {
  accessPolicy: "public",
  startTime: 0,
  endTime: 60,
  inputs: [
    {
      type: "audio",
      swapTrackUrl:
        "https://file-examples.com/storage/fe0e9b723466913cf9611b7/2017/11/file_example_MP3_700KB.mp3",
      imposeTracks: [
        {
          url:
            "http://commondatastorage.googleapis.com/codeskulptor-demos/riceracer_assets/fx/engine-2.ogg",
          startTime: 0,
          endTime: 5,
          fadeInLevel: 1,
          fadeOutLevel: 4,
        },
      ],
    },
  ],
  metadata: {},
  subtitles: {
    languageName: "english",
    metadata: {},
    languageCode: "en",
  },
  sourceAccess: true,
  mp4Support: "capped_4k",
  summary: {
    generate: true,
  },
  chapters: true,
  namedEntities: true,
  moderation: {
    type: "video",
  },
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
};
```

## Fields

| Field                                                                                                                                     | Type                                                                                                                                      | Required                                                                                                                                  | Description                                                                                                                               | Example                                                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------- |
| `accessPolicy`                                                                                                                            | [operations.DirectUploadVideoMediaAccessPolicy](../../models/operations/directuploadvideomediaaccesspolicy.md)                            | :heavy_check_mark:                                                                                                                        | Determines if access to the streamed content is kept private or available to all.                                                         | public                                                                                                                                    |
| `startTime`                                                                                                                               | *number*                                                                                                                                  | :heavy_minus_sign:                                                                                                                        | Start time indicates where encoding should begin within the video file, in seconds.                                                       | 0                                                                                                                                         |
| `endTime`                                                                                                                                 | *number*                                                                                                                                  | :heavy_minus_sign:                                                                                                                        | End time indicates where encoding should end within the video file, in seconds.                                                           | 60                                                                                                                                        |
| `inputs`                                                                                                                                  | *operations.Input*[]                                                                                                                      | :heavy_minus_sign:                                                                                                                        | N/A                                                                                                                                       |                                                                                                                                           |
| `metadata`                                                                                                                                | [operations.DirectUploadVideoMediaMetadata](../../models/operations/directuploadvideomediametadata.md)                                    | :heavy_minus_sign:                                                                                                                        | Tag a video in "key" : "value" pairs for searchable metadata. Maximum 10 entries, 255 characters each.                                    | {<br/>"key1": "value1"<br/>}                                                                                                              |
| `subtitles`                                                                                                                               | [operations.Subtitles](../../models/operations/subtitles.md)                                                                              | :heavy_minus_sign:                                                                                                                        | Generates subtitle files for audio/video files.<br/>                                                                                      |                                                                                                                                           |
| `optimizeAudio`                                                                                                                           | *boolean*                                                                                                                                 | :heavy_minus_sign:                                                                                                                        | Enhance the quality and volume of the audio track. This is available for pre-recorded content only.<br/>                                  | true                                                                                                                                      |
| `maxResolution`                                                                                                                           | [operations.MaxResolution](../../models/operations/maxresolution.md)                                                                      | :heavy_minus_sign:                                                                                                                        | Determines the highest quality resolution available.<br/>                                                                                 | 1080p                                                                                                                                     |
| `sourceAccess`                                                                                                                            | *boolean*                                                                                                                                 | :heavy_minus_sign:                                                                                                                        | The sourceAccess parameter determines whether the original media file is accessible. Set to true to enable access or false to restrict it | true                                                                                                                                      |
| `mp4Support`                                                                                                                              | [operations.DirectUploadVideoMediaMp4Support](../../models/operations/directuploadvideomediamp4support.md)                                | :heavy_minus_sign:                                                                                                                        | Generates MP4 video up to 4K ("capped_4k"), m4a audio only ("audioOnly"), or both for offline viewing.<br/>                               | capped_4k                                                                                                                                 |
| `summary`                                                                                                                                 | [operations.Summary](../../models/operations/summary.md)                                                                                  | :heavy_minus_sign:                                                                                                                        | N/A                                                                                                                                       |                                                                                                                                           |
| `chapters`                                                                                                                                | *boolean*                                                                                                                                 | :heavy_minus_sign:                                                                                                                        | Enable or disable the chapters feature for the media. Set to `true` to enable chapters or `false` to disable.<br/>                        | true                                                                                                                                      |
| `namedEntities`                                                                                                                           | *boolean*                                                                                                                                 | :heavy_minus_sign:                                                                                                                        | Enable or disable named entity extraction. Set to `true` to enable or `false` to disable.<br/>                                            | true                                                                                                                                      |
| `moderation`                                                                                                                              | [operations.DirectUploadVideoMediaModeration](../../models/operations/directuploadvideomediamoderation.md)                                | :heavy_minus_sign:                                                                                                                        | N/A                                                                                                                                       |                                                                                                                                           |
| `accessRestrictions`                                                                                                                      | [operations.DirectUploadVideoMediaAccessRestrictions](../../models/operations/directuploadvideomediaaccessrestrictions.md)                | :heavy_minus_sign:                                                                                                                        | N/A                                                                                                                                       |                                                                                                                                           |