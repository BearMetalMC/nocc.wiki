No Command Confirm comes with support for controlling the behavior of the mod via a datapack. This is most useful for server owners and map creators who make frequent use of dialogs, signs, books, and chat messages to run commands and functions.

***

### Datapack Structure

NoCC uses a single `settings.json` file in the pack to control behavior. This should be placed at `data/<namespace>/nocc_config/settings.json` - note: the namespace does not matter, but in order to make it simple to manage, you should only ever have one `settings.json` in the `nocc` namespace.

The content of this file closely mirrors the default [config file](linktothething) with some slight differences. The patterns are optional and an additional field called "locked" is required.

```json
{
  "mode": "VANILLA", // Required, "VANILLA" | "DANGEROUS_ONLY" | "SAFE_LIST_ONLY" | "OFF"
  "confirmPatterns": ["some regular expression"], // Optional
  "bypassPatterns": ["some regular expression"], // Optional
  "locked": true, // Required, true | false
}
```

- `"mode"` (required): The method used to determine if the prompt appears
  - `"VANILLA"` - the default behavior
  - `"DANGEROUS_ONLY"` - only show the prompt if the command in question matches any of the "confirmPatterns"
  - `"SAFE_LIST_ONLY"` - only show the prompt if the command in question doesn't match any of the "bypassPatterns"
  - `"OFF"` - never show the prompt
- `"confirmPatterns"` (optional): The patterns to match when `mode` is set to `DANGEROUS_ONLY`
- `"bypassPatterns"` (optional): The patterns to match when `mode` is set to `SAFE_LIST_ONLY`
- `"locked"` (required): determines whether or not the player can change the mode.
  - `true` - the player cannot change the mode
  - `false` - the player can change modes

### Tips

It's not really recommended to use custom patterns unless you know what you are doing. The defaults provided in the config are usually good enough. The safest way to use them is to type the exact command that you want to allow or block.

It's also not recommended to set `"locked"` to false as that can lead to an inconsistent player experience, but that is subjective and context dependent.