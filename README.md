# Laravel OS plugin registry

Want to publish a plugin preview? Put `os-plugin.json` in the root of your public GitHub repository, commit your images, and add one entry to [registry.json](registry.json). [Hello](https://github.com/aarondfrancis/os-plugin-hello/blob/main/os-plugin.json) is a working example.

## Write the listing

Use the [v1 listing schema](schemas/plugin.v1.json) for editor completion and validation. The catalog reads the summary on the browse page and the full description on the plugin page. Use plain text. Give each screenshot a short description of what the reader will see.

```json
{
  "$schema": "https://raw.githubusercontent.com/aarondfrancis/os-plugins/main/schemas/plugin.v1.json",
  "schemaVersion": 1,
  "id": "hello",
  "name": "Hello",
  "summary": "Check which version of Hello is running.",
  "description": "Open Hello after deployment to see the installed version.",
  "author": { "name": "Aaron Francis", "github": "aarondfrancis" },
  "category": "Developer tools",
  "keywords": ["testing", "deployment"],
  "icon": "store/icon.png",
  "screenshots": [
    { "path": "store/light.png", "alt": "Hello showing the installed version" }
  ]
}
```

Only `schemaVersion`, `id`, `name`, `summary`, `description` and `author.name` are required. Use the same ID as your Go plugin manifest. Keep the JSON file under 32 KiB.

Use a square icon and up to eight PNG, JPEG or WebP screenshots. Paths start at the root of the plugin repository and use the same Git ref as the listing. Keep file names simple, like `store/dark-mode.png`. Use demo data in public screenshots.

## Register the repository

Add an entry to the `plugins` array in [registry.json](registry.json) and open a pull request. Each ID and repository must be unique. The [registry schema](schemas/registry.v1.json) defines the format.

```json
{ "id": "hello", "repository": "aarondfrancis/os-plugin-hello", "ref": "main" }
```

With `main`, you can update your listing by pushing to your own repository. For a fixed preview, use a commit SHA. The catalog fetches `https://raw.githubusercontent.com/{repository}/{ref}/os-plugin.json` and resolves images alongside it. Allow a few minutes for GitHub and the workspace cache to pick up changes.

## Installation

The registry supplies previews. Each host decides which releases it can install. Personal OS checks the plugin ID and repository against its reviewed releases and verifies the archive checksum during the build. Changing a preview cannot select a different archive or version.

## Point Personal OS at another registry

Set `OS_PLUGIN_REGISTRY` to the new GitHub `owner/repository` and redeploy the host. The default is `aarondfrancis/os-plugins`. The host reads `registry.json` from the `main` branch, so a registry move can keep every plugin repository and listing in place.

Personal OS caches the catalog for five minutes. If it can’t refresh the registry, it can show a saved copy for up to 24 hours. Installed plugins keep their local controls even when a listing disappears.
