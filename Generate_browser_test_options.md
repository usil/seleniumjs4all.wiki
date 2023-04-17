# Generate browserOptions.json and testOptions.json

If you want to generate default browserOptions.json and testOptions.json in your project need added this command ```selenium4all-generate-files``` in your package scripts.

## Example

```json
{
  "name": "selenium4all",
  "version": "1.0.2",
  ...
  "scripts": {
   ...
    "generate" : "selenium4all-generate-files"
  }
}

```

Then you can execute

```bash
npm run generate
```