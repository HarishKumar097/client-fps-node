# PlaybackIdUserAgents

Restrictions based on the user agent (which is typically a string sent by browsers or bots identifying themselves).

## Example Usage

```typescript
import { PlaybackIdUserAgents } from "client-sdk-fps/models";

let value: PlaybackIdUserAgents = {
  defaultPolicy: "allow",
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                | Example                                                                                    |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `defaultPolicy`                                                                            | [models.PlaybackIdUserAgentsDefaultPolicy](../models/playbackiduseragentsdefaultpolicy.md) | :heavy_minus_sign:                                                                         | This sets the default behavior for user agent access (either "allow" or "deny").           | allow                                                                                      |
| `allow`                                                                                    | *string*[]                                                                                 | :heavy_minus_sign:                                                                         | A list of specific user agents that are allowed to access the resource.                    |                                                                                            |
| `deny`                                                                                     | *string*[]                                                                                 | :heavy_minus_sign:                                                                         | A list of specific user agents that are blocked.                                           |                                                                                            |