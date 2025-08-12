# CreatePlaylistRequestMetadata

Required when playlist type is smart - media created between startDate and endDate of createdDate will be add, similarily updatedDate (Optional)

## Example Usage

```typescript
import { CreatePlaylistRequestMetadata } from "client-sdk-fps/models";

let value: CreatePlaylistRequestMetadata = {};
```

## Fields

| Field                                                                                    | Type                                                                                     | Required                                                                                 | Description                                                                              |
| ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `createdDate`                                                                            | [models.CreatePlaylistRequestCreatedDate](../models/createplaylistrequestcreateddate.md) | :heavy_minus_sign:                                                                       | N/A                                                                                      |
| `updatedDate`                                                                            | [models.CreatePlaylistRequestUpdatedDate](../models/createplaylistrequestupdateddate.md) | :heavy_minus_sign:                                                                       | N/A                                                                                      |