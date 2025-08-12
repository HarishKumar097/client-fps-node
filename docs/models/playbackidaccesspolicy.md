# PlaybackIdAccessPolicy

Determines if access to the streamed content is kept private or available to all.

## Example Usage

```typescript
import { PlaybackIdAccessPolicy } from "client-sdk-fps/models";

let value: PlaybackIdAccessPolicy = "public";
```

## Values

```typescript
"public" | "private" | "drm"
```