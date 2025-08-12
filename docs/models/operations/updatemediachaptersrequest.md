# UpdateMediaChaptersRequest

## Example Usage

```typescript
import { UpdateMediaChaptersRequest } from "client-sdk-fps/models/operations";

let value: UpdateMediaChaptersRequest = {
  mediaId: "4fa85f64-5717-4562-b3fc-2c963f66afa6",
};
```

## Fields

| Field                                                                                                  | Type                                                                                                   | Required                                                                                               | Description                                                                                            | Example                                                                                                |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `mediaId`                                                                                              | *string*                                                                                               | :heavy_check_mark:                                                                                     | The unique identifier assigned to the media when created. The value should be a valid UUID.<br/>       | 4fa85f64-5717-4562-b3fc-2c963f66afa6                                                                   |
| `requestBody`                                                                                          | [operations.UpdateMediaChaptersRequestBody](../../models/operations/updatemediachaptersrequestbody.md) | :heavy_minus_sign:                                                                                     | N/A                                                                                                    | {<br/>"chapters": true<br/>}                                                                           |