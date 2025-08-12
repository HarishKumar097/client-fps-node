# Moderation

## Example Usage

```typescript
import { Moderation } from "client-sdk-fps/models";

let value: Moderation = {
  type: "video",
};
```

## Fields

| Field                                                                 | Type                                                                  | Required                                                              | Description                                                           | Example                                                               |
| --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- | --------------------------------------------------------------------- |
| `type`                                                                | [models.CreateMediaRequestType](../models/createmediarequesttype.md)  | :heavy_check_mark:                                                    | Defines the type of input. Possible values include video, audio, av.<br/> | video                                                                 |