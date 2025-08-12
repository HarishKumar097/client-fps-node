# DirectUploadResponse

## Example Usage

```typescript
import { DirectUploadResponse } from "client-sdk-fps/models";

let value: DirectUploadResponse = {
  playbackIds: [
    {
      id: "6ta85f64-5717-4562-b3fc-2c963f66afa6",
      accessPolicy: "public",
      accessRestrictions: {
        domains: {
          defaultPolicy: "allow",
        },
        userAgents: {
          defaultPolicy: "allow",
        },
      },
    },
  ],
  metadata: {},
};
```

## Fields

| Field                                                                                                                                                                                                                                                                  | Type                                                                                                                                                                                                                                                                   | Required                                                                                                                                                                                                                                                               | Description                                                                                                                                                                                                                                                            | Example                                                                                                                                                                                                                                                                |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `playbackIds`                                                                                                                                                                                                                                                          | [models.PlaybackId](../models/playbackid.md)[]                                                                                                                                                                                                                         | :heavy_minus_sign:                                                                                                                                                                                                                                                     | N/A                                                                                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                        |
| `metadata`                                                                                                                                                                                                                                                             | [models.DirectUploadResponseMetadata](../models/directuploadresponsemetadata.md)                                                                                                                                                                                       | :heavy_minus_sign:                                                                                                                                                                                                                                                     | You can search for videos with specific key value pairs using metadata, when you tag a video in "key" : "value" pairs. Dynamic Metadata allows you to define a key that allows any value pair. You can have maximum of 255 characters and upto 10 entries are allowed. | {<br/>"key1": "value1"<br/>}                                                                                                                                                                                                                                           |