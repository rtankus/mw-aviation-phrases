# MW Aviation Phrases

Community-maintained list of foreign words, greetings, and phrases commonly heard in aviation — with definitions sourced from Merriam-Webster where possible.

Used by the [MW Dictionary Chrome Extension](https://github.com/) and [VS Code Extension](https://github.com/).

## Using this list

Set the raw URL in the extension settings:

```
https://raw.githubusercontent.com/YOUR_USERNAME/mw-aviation-phrases/main/phrases.json
```

The extension fetches this file and caches it locally. Click **Refresh** in the Phrases tab to pull the latest.

## Suggesting a phrase

[Open an issue](../../issues/new?labels=phrase-suggestion&title=Suggest+a+phrase&body=**Phrase:**%0A%0A**Origin+%28language+%2F+etymology%29:**%0A%0A**Category:**+%28distress+%7C+urgency+%7C+acknowledgment+%7C+approach+%7C+military+%7C+fuel+%7C+time+%7C+phonetics+%7C+transponder+%7C+greeting%29%0A%0A**Definition:**%0A%0A**Example+sentence:**%0A%0A**MW+entry+%28if+it+exists%29:**) using the template and a maintainer will add it to `phrases.json`.

Or fork the repo, edit `phrases.json` directly, and open a pull request.

## phrases.json format

```json
{
  "version": "1",
  "phrases": [
    {
      "phrase": "Mayday",
      "origin": "French (m'aider — help me)",
      "category": "distress",
      "definition": "International radio distress signal indicating a life-threatening emergency.",
      "mwEntry": "mayday",
      "example": "Mayday, mayday, mayday — engine failure, descending through FL200."
    }
  ]
}
```

| Field | Required | Notes |
|---|---|---|
| `phrase` | Yes | The word or phrase |
| `origin` | Yes | Language and etymology |
| `category` | Yes | One of the categories listed above |
| `definition` | Yes | Plain-English definition |
| `mwEntry` | No | MW dictionary slug (leave blank if not in MW) |
| `example` | No | Example sentence as heard on radio |

## Categories

| Category | Description |
|---|---|
| `distress` | Emergency signals |
| `urgency` | Serious but non-emergency signals |
| `acknowledgment` | Confirmation and compliance phrases |
| `approach` | Landing and approach procedures |
| `military` | Military aviation terms |
| `fuel` | Fuel state terminology |
| `time` | Time references (Zulu, etc.) |
| `phonetics` | NATO phonetic alphabet and pronunciation conventions |
| `transponder` | Transponder and radar terms |
| `greeting` | Informal greetings used on international frequencies |

## Contributing

All contributions welcome. Please keep definitions factual and concise. If a phrase exists in Merriam-Webster, add the `mwEntry` slug so the extension can link to the full definition.
