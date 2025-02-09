# Config
to change the default behavior of the bot you can modify its **config**.

## Commands
### `/settings config`
edits the configuration for your guild.
#### usage
> `settings config <key> <value>`
### `/settings viewconfig`
views the current configuration for your guild.
#### usage
> `setting viewconfig`

## Default config
```json
{
  "woke_min": "0",
  "woke_max": "100",
  "prefix": {
     "prefix": ">",
     "prefix_enabled": true
  }
}
```

### `woke_min`
> Minimum value for /fun wokemeter.
### `woke_max`
> Maximum value for /fun wokemeter.
### `prefix`
> Prefix for the bot.
### `prefix_enabled`
> Toggles if the bot reacts to the prefix.