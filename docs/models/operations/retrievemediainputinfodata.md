# RetrieveMediaInputInfoData

## Example Usage

```typescript
import { RetrieveMediaInputInfoData } from "client-sdk-fps/models/operations";

let value: RetrieveMediaInputInfoData = {
  configuration: {
    url:
      "https://static.fastpix.io/gtv-videos-bucket/sample/ForBiggerJoyrides.mp4",
  },
  file: {
    containerFormat: "mp4",
    tracks: [
      {
        type:
          "{\"availableValue\":\"video\",\"possibleValue\":\"video, audio, subtitle\"}",
      },
    ],
  },
};
```

## Fields

| Field                                                                                                                         | Type                                                                                                                          | Required                                                                                                                      | Description                                                                                                                   |
| ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `configuration`                                                                                                               | [operations.Configuration](../../models/operations/configuration.md)                                                          | :heavy_minus_sign:                                                                                                            | Represents a collection of configuration details. Each object provides specific information about a particular configuration. |
| `file`                                                                                                                        | [operations.FileT](../../models/operations/filet.md)                                                                          | :heavy_minus_sign:                                                                                                            | Contains metadata and structural details about the media file, including its container format and individual tracks.          |