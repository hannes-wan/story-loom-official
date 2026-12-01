# Check a Fountain-to-FDX screenplay handoff

When you send a screenplay as FDX, make three checks before handing it off. Confirm the production scene numbers, verify the spelling of mixed-case character cues, and decide how to share any author notes the recipient needs.

These are two original exports of the same built-in *The Last Letter* sample, produced by the Story Loom 0.1.4 Linux release. Download [the Fountain file](the-last-letter.fountain) and [the basic FDX file](the-last-letter.fdx) using the Raw or download action on each file page. Both are small text files. You can compare them with a text editor or run the checks below.

## What the two exports contain

| Check | Fountain | Story Loom 0.1.4 basic FDX |
| --- | --- | --- |
| Numbered scene | `INT. EMPTY STATION - NIGHT #1#` | A `Scene Heading` paragraph with `Number="1"`. The heading text ends at `NIGHT`. |
| Unnumbered scene | `EXT. STATION - NIGHT` | A `Scene Heading` paragraph with no `Number` attribute. The exporter leaves this scene unnumbered. |
| Mixed-case character | `@McClane` followed immediately by dialogue | A `Character` paragraph containing `McClane`, followed by a separate `Dialogue` paragraph. The capital letters and lowercase letters stay as written. |
| Author note | `[[Internal note; never narrated.]]` | The basic exporter omits this note. Its text never appears in the FDX body or title page. |

The at-sign tells a Fountain parser to treat the mixed-case name as a character cue. FDX stores the type on the paragraph, so its text can be just `McClane`. Similarly, the hash delimiters in `#1#` become a separate number attribute in the XML.

## Verify the samples independently

Put both files in a scratch directory. The first check uses Node.js and a pinned external Fountain parser, and the second uses Python 3's XML parser. Both commands inspect the supplied files directly.

```sh
npm install --no-save --ignore-scripts fountain-js@1.2.4
node <<'JS'
const assert = require('node:assert/strict');
const fs = require('node:fs');
const { Fountain } = require('fountain-js');

const source = fs.readFileSync('the-last-letter.fountain', 'utf8');
const { tokens } = new Fountain().parse(source, true);
const headings = tokens.filter(token => token.type === 'scene_heading');
assert.deepEqual(headings.map(token => [token.text, token.scene_number]), [
  ['INT. EMPTY STATION - NIGHT', '1'],
  ['EXT. STATION - NIGHT', undefined],
]);
const speaker = tokens.findIndex(token =>
  token.type === 'character' && token.text === 'McClane');
assert.ok(speaker >= 0 && source.includes('@McClane\n'));
assert.equal(tokens[speaker + 1].type, 'dialogue');
assert.ok(tokens.some(token =>
  token.type === 'note' && token.text === 'Internal note; never narrated.'));
console.log('Fountain: scene 1, one unnumbered scene, McClane dialogue, author note');
JS
```

```sh
python3 - <<'PY'
import xml.etree.ElementTree as ET

root = ET.parse("the-last-letter.fdx").getroot()
assert root.tag == "FinalDraft" and root.get("DocumentType") == "Script"
paragraphs = root.findall("./Content/Paragraph")

def paragraph_text(paragraph):
    return "".join(part.text or "" for part in paragraph.findall("./Text"))

headings = [paragraph for paragraph in paragraphs
            if paragraph.get("Type") == "Scene Heading"]
assert [(paragraph_text(p), p.get("Number")) for p in headings] == [
    ("INT. EMPTY STATION - NIGHT", "1"),
    ("EXT. STATION - NIGHT", None),
]
speaker = next(index for index, paragraph in enumerate(paragraphs)
               if paragraph.get("Type") == "Character"
               and paragraph_text(paragraph) == "McClane")
assert paragraphs[speaker + 1].get("Type") == "Dialogue"
assert paragraph_text(paragraphs[speaker + 1]).startswith("The next train leaves")
assert "Internal note; never narrated." not in "".join(root.itertext())
print("Basic FDX: scene 1, one unnumbered scene, McClane dialogue, author note omitted")
PY
```

## Read the scene numbers back in a second workflow

If a call sheet refers to scene 1, a matching slugline alone is easy to mistake for a match. Try converting the supplied Fountain file with [Screenplain 0.12.0](https://pypi.org/project/screenplain/0.12.0/). Run `screenplain the-last-letter.fountain screenplain.fdx` in the same directory as the samples, then compare the FDX files:

```sh
python3 - <<'PY'
import xml.etree.ElementTree as ET

for filename in ("the-last-letter.fdx", "screenplain.fdx"):
    print(filename)
    for scene in ET.parse(filename).findall("./Content/Paragraph[@Type='Scene Heading']"):
        heading = "".join(part.text or "" for part in scene.findall("Text"))
        print("  ", scene.get("Number", "(unnumbered)"), heading)
PY
```

In this sample, the Story Loom export reports `1` for the empty station and leaves the exterior unnumbered. The Screenplain export leaves both unnumbered. All 17 body paragraphs match in type, order and text, including `LUNA (O.S.)` and the parenthetical `(quietly)`. Before distributing sides, have the recipient read one numbered scene and one deliberately unnumbered scene back against the breakdown.

## Apply the check to your own draft

1. Keep the editable draft. If collaborators need the note, send a reviewed Fountain copy or a separate note keyed to the relevant scene. Read the Fountain text before sharing it because the file itself contains any author notes it preserves.
2. When exporting **Basic FDX**, read the compatibility warning before you save. For a production draft, compare the scene numbers against the draft you agreed to use, including any unnumbered scenes.
3. Ask the recipient to open the FDX in their editor and check the first scene number and the first mixed-case cue. The XML check verifies the supplied exporter output. Layout and display choices in another editor need their own check.

The Community Edition is free for writing, outlining, local table reads, and PDF preview. Saving native projects and exporting Fountain, FDX, PDF, or WAV requires an optional license. The two supplied exports can be inspected independently of the application. The samples are original Story Loom demonstration material distributed under the repository's [existing notice](../../LICENSE.md).

[Story Loom export instructions](https://hannes-software.com/story-loom/help/export-pdf-wav-fountain-and-fdx/)
