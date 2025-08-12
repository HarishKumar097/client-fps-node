# SubtitleInput

Generates subtitle files for audio/video files.

## Example Usage

```typescript
import { SubtitleInput } from "client-sdk-fps/models";

let value: SubtitleInput = {
  type: "subtitle",
  url:
    "http://commondatastorage.googleapis.com/codeskulptor-assets/sounddogs/thrust.vtt",
  languageName: "english",
  languageCode: "en-US",
};
```

## Fields

| Field                                                                            | Type                                                                             | Required                                                                         | Description                                                                      | Example                                                                          |
| -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| `type`                                                                           | *string*                                                                         | :heavy_check_mark:                                                               | Defines the type of input.<br/>                                                  | subtitle                                                                         |
| `url`                                                                            | *string*                                                                         | :heavy_check_mark:                                                               | The direct URL of the subtitle file.                                             | http://commondatastorage.googleapis.com/codeskulptor-assets/sounddogs/thrust.vtt |
| `languageName`                                                                   | *string*                                                                         | :heavy_check_mark:                                                               | Name of the language in which the subtitles will be generated.                   | english                                                                          |
| `languageCode`                                                                   | [models.SubtitleInputLanguageCode](../models/subtitleinputlanguagecode.md)       | :heavy_check_mark:                                                               | The BCP 47 language code representing the language of the generated track.<br/>  | en-US                                                                            |