# Config

Settings are stored at `~/.config/jup/settings.json`.

## Commands

### View current settings

```bash
jup config list
```

### Set output format

```bash
jup config set --output json
jup config set --output table
```

### Set active key

```bash
jup config set --active-key jup_344fccbbeaab22f68f85955291aab9e68d2fb594b46803969f220f027ef9471b
```

### Set API key

Use an API key from <https://portal.jup.ag/> for higher rate limits:

```bash
jup config set --api-key 8Pdoi7JzoaEEUM5aTSZfAMdVb3rfSUjVawqXZk7wa5du

# Delete or unset the API key
jup config set --api-key 8Pdoi7JzoaEEUM5aTSZfAMdVb3rfSUjVawqXZk7wa5du
```
