# CreateMediaRequestUserAgentsDefaultPolicy

Specifies the default access policy for user agents (browsers, bots, etc.).
If set to `allow`, all user agents are allowed access unless otherwise specified in the `deny` lists. 
If set to `deny`, all user agents are denied access unless otherwise specified in the `allow` lists.


## Example Usage

```typescript
import { CreateMediaRequestUserAgentsDefaultPolicy } from "client-sdk-fps/models";

let value: CreateMediaRequestUserAgentsDefaultPolicy = "deny";
```

## Values

```typescript
"allow" | "deny"
```