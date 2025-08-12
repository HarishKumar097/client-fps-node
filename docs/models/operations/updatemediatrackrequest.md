# UpdateMediaTrackRequest

## Example Usage

```typescript
import { UpdateMediaTrackRequest } from "client-sdk-fps/models/operations";

let value: UpdateMediaTrackRequest = {
  trackId: "4fa85f64-5717-4562-b3fc-2c963f66afa6",
  mediaId: "4fa85f64-5717-4562-b3fc-2c963f66afa6",
};
```

## Fields

| Field                                                                                                             | Type                                                                                                              | Required                                                                                                          | Description                                                                                                       | Example                                                                                                           |
| ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| `trackId`                                                                                                         | *string*                                                                                                          | :heavy_check_mark:                                                                                                | When creating the media, FastPix assigns a universally unique identifier with a maximum length of 255 characters. | 4fa85f64-5717-4562-b3fc-2c963f66afa6                                                                              |
| `mediaId`                                                                                                         | *string*                                                                                                          | :heavy_check_mark:                                                                                                | When creating the media, FastPix assigns a universally unique identifier with a maximum length of 255 characters. | 4fa85f64-5717-4562-b3fc-2c963f66afa6                                                                              |
| `updateTrackRequest`                                                                                              | [models.UpdateTrackRequest](../../models/updatetrackrequest.md)                                                   | :heavy_minus_sign:                                                                                                | N/A                                                                                                               |                                                                                                                   |