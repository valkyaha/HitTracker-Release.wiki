# Language SDK

NYA Core supports multiple languages through JSON-based translation files.

## Language File Structure

```json
{
  "info": {
    "id": "es",
    "name": "Spanish",
    "native_name": "Español",
    "author": "Community",
    "version": "1.0.0"
  },
  "strings": {
    "key.path": "Translated text"
  }
}
```

## File Location

```
languages/
├── en.json     # English (default)
├── es.json     # Spanish
├── ja.json     # Japanese
├── de.json     # German
└── ...
```

## Translation Keys

Keys use dot-notation:

### Navigation

```json
{
  "nav.counter": "Counter",
  "nav.games": "Games",
  "nav.splits": "Splits",
  "nav.multirun": "Multi-Run",
  "nav.obs": "OBS",
  "nav.settings": "Settings"
}
```

### Counter View

```json
{
  "counter.hits": "HITS",
  "counter.total": "TOTAL",
  "counter.pb": "PB",
  "counter.delta": "DELTA",
  "counter.ahead": "ahead",
  "counter.behind": "behind"
}
```

### Common Actions

```json
{
  "common.save": "Save",
  "common.cancel": "Cancel",
  "common.delete": "Delete",
  "common.edit": "Edit",
  "common.confirm": "Confirm"
}
```

### Status Messages

```json
{
  "status.idle": "Idle",
  "status.active": "Active",
  "status.completed": "Completed",
  "status.practice": "Practice Mode"
}
```

## Creating a Translation

### Step 1: Copy Base File

```bash
cp languages/en.json languages/xx.json
```

Replace `xx` with ISO 639-1 language code.

### Step 2: Update Info

```json
{
  "info": {
    "id": "xx",
    "name": "Language Name",
    "native_name": "Native Name",
    "author": "Your Name",
    "version": "1.0.0"
  }
}
```

### Step 3: Translate Strings

Keep keys intact, translate values:

```json
{
  "nav.counter": "Your Translation"
}
```

### Step 4: Test

1. Place in `languages/` folder
2. Restart NYA Core
3. Select in Settings > Language
4. Check all views

## Guidelines

### Keep It Concise

UI space is limited:
- Good: "Guardar"
- Bad: "Guardar los cambios actuales"

### Preserve Placeholders

Some strings have placeholders:

```json
{
  "stats.hits_count": "{count} hits"
}
```

Keep `{count}` in translation:

```json
{
  "stats.hits_count": "{count} golpes"
}
```

### Maintain Consistency

- Use same word for "split" everywhere
- Keep formal/informal tone consistent

### Preserve Case

If original is uppercase, keep it:

```json
{
  "counter.hits": "GOLPES"
}
```

## Fallback Behavior

If translation missing:
1. English fallback used
2. Console warning shown
3. Key displayed if no fallback

## Contributing

1. Fork [NYA-Core-Assets](https://github.com/valkyaha/NYA-Core-Assets)
2. Add/update language file
3. Test thoroughly
4. Submit pull request

### Checklist

- [ ] All keys translated
- [ ] No placeholder errors
- [ ] UTF-8 encoding
- [ ] Tested in application
- [ ] Native speaker review

## Troubleshooting

### Characters Not Displaying

- Ensure UTF-8 encoding
- Check font support
- Verify valid JSON

### Missing Translations

- Check key spelling
- Verify JSON syntax
- Check console for errors
