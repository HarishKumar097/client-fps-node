<!-- Start SDK Example Usage [usage] -->
```typescript
import { ClientSDKFps } from "client-sdk-fps";

const clientSDKFps = new ClientSDKFps({
  security: {
    username: "",
    password: "",
  },
});

async function run() {
  const result = await clientSDKFps.inputVideo.createMedia({
    inputs: [
      {
        type: "video",
        url: "https://static.fastpix.io/sample.mp4",
      },
    ],
    metadata: {},
    accessPolicy: "public",
  });

  console.log(result);
}

run();

```
<!-- End SDK Example Usage [usage] -->