# UpdateAPlaylistRequest

## Example Usage

```typescript
import { UpdateAPlaylistRequest } from "client-sdk-fps/models/operations";

let value: UpdateAPlaylistRequest = {
  playlistId: "<id>",
};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           | Example                                                               |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `playlistId`                                                          | *string*                                                              | :heavy_check_mark:                                                    | The unique id of the playlist you want to retrieve.                   |                                                                       |
| `updatePlaylistRequest`                                               | [models.UpdatePlaylistRequest](../../models/updateplaylistrequest.md) | :heavy_minus_sign:                                                    | N/A                                                                   | {<br/>"name": "updated name",<br/>"description": "updated description"<br/>} |