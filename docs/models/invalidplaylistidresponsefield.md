# InvalidPlaylistIdResponseField

## Example Usage

```typescript
import { InvalidPlaylistIdResponseField } from "client-sdk-fps/models";

let value: InvalidPlaylistIdResponseField = {
  field: "fieldName",
  message: "must not be null",
};
```

## Fields

| Field                                                       | Type                                                        | Required                                                    | Description                                                 | Example                                                     |
| ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- | ----------------------------------------------------------- |
| `field`                                                     | *string*                                                    | :heavy_minus_sign:                                          | Displays the specific field associated with the error.      | fieldName                                                   |
| `message`                                                   | *string*                                                    | :heavy_minus_sign:                                          | A descriptive message providing more details for the error. | must not be null                                            |