# CreateMediaResponse

Media is created successfully

## Example Usage

```typescript
import { CreateMediaResponse } from "client-sdk-fps/models/operations";

let value: CreateMediaResponse = {
  success: true,
  data: [
    {
      id: "ffc4e8dd-544c-4ade-bdf1-ac31cb4e6b8f",
      trial: false,
      status: "failed",
      createdAt: new Date("2025-01-09T06:39:13.759544Z"),
      updatedAt: new Date("2025-01-09T06:39:13.759588Z"),
      playbackIds: [
        {
          id: "df5be71b-96dc-4edd-bdba-dcc43ab60309",
          accessPolicy: "public",
          accessRestrictions: {
            domains: {
              defaultPolicy: "allow",
              allow: [],
              deny: [],
            },
            userAgents: {
              defaultPolicy: "allow",
              allow: [],
              deny: [],
            },
          },
        },
      ],
      metadata: {},
    },
  ],
};
```

## Fields

| Field                                                               | Type                                                                | Required                                                            | Description                                                         | Example                                                             |
| ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------- |
| `success`                                                           | *boolean*                                                           | :heavy_minus_sign:                                                  | Demonstrates whether the request is successful or not.              | true                                                                |
| `data`                                                              | [models.CreateMediaResponse](../../models/createmediaresponse.md)[] | :heavy_minus_sign:                                                  | Displays the result of the request.                                 |                                                                     |