# PlaybackIdDomains

Restrictions based on the originating domain of a request (e.g., whether requests from certain websites should be allowed or blocked).

## Example Usage

```typescript
import { PlaybackIdDomains } from "client-sdk-fps/models";

let value: PlaybackIdDomains = {
  defaultPolicy: "allow",
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          | Example                                                                              |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `defaultPolicy`                                                                      | [models.PlaybackIdDomainsDefaultPolicy](../models/playbackiddomainsdefaultpolicy.md) | :heavy_minus_sign:                                                                   | This sets the default behavior for domain access (either "allow" or "deny").         | allow                                                                                |
| `allow`                                                                              | *string*[]                                                                           | :heavy_minus_sign:                                                                   | A list of domains that are explicitly allowed access.                                |                                                                                      |
| `deny`                                                                               | *string*[]                                                                           | :heavy_minus_sign:                                                                   | A list of domains that are explicitly blocked from accessing the resource.           |                                                                                      |