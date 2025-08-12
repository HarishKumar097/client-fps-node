# FileT

Contains metadata and structural details about the media file, including its container format and individual tracks.

## Example Usage

```typescript
import { FileT } from "client-sdk-fps/models/operations";

let value: FileT = {
  containerFormat: "mp4",
  tracks: [
    {
      type:
        "{\"availableValue\":\"video\",\"possibleValue\":\"video, audio, subtitle\"}",
    },
  ],
};
```

## Fields

| Field                                                                                  | Type                                                                                   | Required                                                                               | Description                                                                            | Example                                                                                |
| -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `containerFormat`                                                                      | *string*                                                                               | :heavy_minus_sign:                                                                     | Holds different types of multimedia data in a single file.                             | mp4                                                                                    |
| `tracks`                                                                               | [models.Track](../../models/track.md)[]                                                | :heavy_minus_sign:                                                                     | Represents the individual tracks within the media, such as video, audio, and subtitle. |                                                                                        |