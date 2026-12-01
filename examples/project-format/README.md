# Preserving a Story Loom screenplay project

A `.storyloom` file holds the editable screenplay and the settings for rehearsing it. The [sample project](the-last-letter.storyloom) is the built-in *The Last Letter*, saved and reopened by Story Loom 0.1.4 on Linux. It is a 5,740-byte UTF-8 JSON document. Its SHA-256 digest is `053ed430dd74e8424ca67747f6d2d91bfa7e86379dd384d4970e7c446d8a2571`.

## Identifying a schema 1 project

Read the top-level `schema_version` field separately from the application version. In this sample it is the integer `1`. An opening brace and a `schema_version` field occur in many JSON formats. The relationships among the following fields give a stronger basis for identification.

| Field | What to check in this file |
| --- | --- |
| `blocks` | The array preserves script order. Each block has its own ID and a tagged `content` object. The first two types are `SceneHeading` and `Action`. |
| `characters` | Each cast member has an ID, a display name and a voice assignment. The `speaker` in the first `Dialogue` block refers to the character named ETHAN. |
| `scene_meta` | The two keys are the block IDs of the two scene headings. The values hold scene information, including summaries. |
| `narration` | Rehearsal settings include the narrator voice, speed and stereo stage settings. The recorded audio is a separate WAV export. |

There are 18 blocks and three characters in this example. A parser should use JSON field names. Indentation, key order, generated IDs and the sample's title are unsuitable as format signatures.

## Preserving and reopening the file

Keep the original project bytes and record their checksum before conversion. To check the sample without changing it, open a copy in Story Loom and inspect the two scenes and the cast. If the application reports a newer schema, retain the original and use a reader that supports that schema.

For a screenplay exchange copy, compare the [Fountain and Final Draft XML exports](../interchange/README.md) from this scene. Keep the native file alongside them when the voice casting and table-read setup matter.

[Story Loom editing instructions](https://hannes-software.com/story-loom/help/write-and-format-screenplay-offline/) · [Repository notice](../../LICENSE.md)
