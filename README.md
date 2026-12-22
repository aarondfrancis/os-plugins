# Laravel OS catalog

Publish your listing and images in your own public GitHub repository. Add the repository to [registry.json](registry.json) so people can find it in the Laravel OS catalog.

| Section | Registry key | File at the root of your repository | Example |
| --- | --- | --- | --- |
| Plugins | `plugins` | `os-plugin.json` | [Hello](https://github.com/aarondfrancis/os-plugin-hello/blob/main/os-plugin.json) |
| Works with Laravel OS | `worksWith` | `os-app.json` | [Dropmunk](https://github.com/aarondfrancis/os-drop/blob/main/os-app.json) |

Use **Works with Laravel OS** for companion apps people set up separately. The catalog links to the repository’s GitHub Releases page. Opening a listing never downloads an app, installs a plugin, or triggers a workspace build.

## Write the listing

Both sections use the [v1 listing schema](schemas/plugin.v1.json). People see the summary in search results and the full description when they open the listing. Use plain text. Give each screenshot a short description of what it shows.

```json
{
  "$schema": "https://raw.githubusercontent.com/aarondfrancis/os-plugins/main/schemas/plugin.v1.json",
  "schemaVersion": 1,
  "id": "hello",
  "name": "Hello",
  "summary": "Check which version of Hello is running.",
  "description": "Open Hello after deployment to see the installed version.",
  "author": { "name": "Aaron Francis", "github": "aarondfrancis" },
  "website": "https://example.com",
  "category": "Developer tools",
  "keywords": ["testing", "deployment"],
  "icon": "store/icon.png",
  "screenshots": [
    { "path": "store/light.png", "alt": "Hello showing the installed version in light mode", "theme": "light" },
    { "path": "store/dark.png", "alt": "Hello showing the installed version in dark mode", "theme": "dark" }
  ]
}
```

Only `schemaVersion`, `id`, `name`, `summary`, `description` and `author.name` are required. Use the ID from the registry. For plugins, it must also match the Go plugin manifest. Keep the JSON file under 32 KiB.

Set `website` to a public `https://` address to link it beside your GitHub repository. Personal OS versions without `website` support skip any listing that includes it, so update the host first.

Use a square icon and up to eight PNG, JPEG or WebP screenshots in total. Paths start at the root of your repository and use the same Git ref as the listing. Keep file names simple, like `store/dark-mode.png`. Use demo data in public screenshots.

Set `theme` to `light` or `dark` on each screenshot that needs a particular background. Leave it out for an image that works in both themes. The gallery follows the workspace theme, including changes to the system appearance in System mode. If no images match, the catalog hides the gallery.

For example, [Dropmunk](https://github.com/aarondfrancis/os-drop#readme) shows the destination picker, connected accounts, recent drops and appearance settings. Each screenshot has a light and dark version. That's eight images in the [listing](https://github.com/aarondfrancis/os-drop/blob/main/os-app.json) and four in the gallery at a time. The animated demo lives in the app's README because the catalog accepts still images only.

## Register the repository

Add an entry to `plugins` or `worksWith` in [registry.json](registry.json) and open a pull request. Keep IDs and repositories unique across both lists. The catalog accepts up to 100 entries in total. The [registry schema](schemas/registry.v1.json) defines the format.

```json
{
  "schemaVersion": 1,
  "plugins": [{ "id": "hello", "repository": "aarondfrancis/os-plugin-hello", "ref": "main" }],
  "worksWith": [{ "id": "os-drop", "repository": "aarondfrancis/os-drop", "ref": "main" }]
}
```

With `main`, you can update your listing by pushing to your own repository. For a fixed preview, use a commit SHA. The catalog fetches the listing and images directly from GitHub. Allow a few minutes for GitHub and the workspace cache to pick up changes.

## Installation

The registry supplies previews. Each host decides which releases it can install. Personal OS checks the plugin ID and repository against its reviewed releases and verifies the archive checksum during the build. Changing a preview cannot select a different archive or version.

## Point Personal OS at another registry

Set `OS_PLUGIN_REGISTRY` to the new GitHub `owner/repository` and redeploy the host. The default is `aarondfrancis/os-plugins`. The host reads `registry.json` from the `main` branch, so a registry move can keep every plugin repository and listing in place.

Personal OS caches the catalog for five minutes. If it can’t refresh the registry, it can show a saved copy for up to 24 hours. Installed plugins keep their local controls even when a listing disappears.
