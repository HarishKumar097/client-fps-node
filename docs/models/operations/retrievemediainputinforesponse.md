# RetrieveMediaInputInfoResponse

Get video media input information

## Example Usage

```typescript
import { RetrieveMediaInputInfoResponse } from "client-sdk-fps/models/operations";

let value: RetrieveMediaInputInfoResponse = {
  success: true,
  data: [
    {
      configuration: {
        url: "https://static.fastpix.io/sample.mp4",
      },
      file: {
        containerFormat: "mp4",
        tracks: [
          {
            id: "00dad16c-555c-454a-b552-38d1ac5a26b3",
            type: "audio",
            closedCaptions: false,
          },
          {
            id: "6eb56a83-9a8b-47a5-94b2-cadb4458cf4d",
            type: "video",
            width: 1280,
            height: 720,
            frameRate: "30/1",
            closedCaptions: false,
          },
        ],
      },
    },
  ],
};
```

## Fields

| Field                                                                                            | Type                                                                                             | Required                                                                                         | Description                                                                                      |
| ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `success`                                                                                        | *boolean*                                                                                        | :heavy_minus_sign:                                                                               | Demonstrates whether the request is successful or not.                                           |
| `data`                                                                                           | [operations.RetrieveMediaInputInfoData](../../models/operations/retrievemediainputinfodata.md)[] | :heavy_minus_sign:                                                                               | Displays the result of the request.                                                              |