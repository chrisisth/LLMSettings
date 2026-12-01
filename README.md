# LLMSettings

- Context: 131072
- Batch Size: 512
- Checkpoints: 16 max
- Keep Model in Memory: off ❌
- K/V Cache: Q8_0
- llama.cpp Arguments Override:
(Copy -> LMStudio -> Import Overrides from Clipboard
```json
{
  "enabled": true,
  "disabledParameters": [
    "--n-gpu-layers"
  ],
  "overrideParameters": [
    {
      "key": "--cache-ram",
      "value": "0"
    },
    {
      "key": "--n-gpu-layers",
      "value": "99"
    },
    {
      "key": "-np",
      "value": "1"
    },
    {
      "key": "--no-context-shift",
      "value": ""
    },
    {
      "key": "--dry-multiplier",
      "value": "0.8"
    },
    {
      "key": "--dry-allowed-length",
      "value": "4"
    }
  ],
  "excludeAllConfig": false
}
```
