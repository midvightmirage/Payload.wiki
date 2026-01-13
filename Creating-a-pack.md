## Creating a pack
To create a pack, you need to make a folder in `payload/packs` folder in your instance. You then need to create a new `JSON` file in this folder, named `pack.json`. Here's how it is supposed to look:
```json
{
  "pack": {
    "name": "Pack Name",
    "id": "pack-id",
    "iconPath": "path/to/your/icon.png",
    "description": "Pack Description",
    "version": "1.0.0",
    "dependencies": {}
  }
}
```
I'll go with detail, what are all the keys in the `JSON` file:
- `"pack"`: it's just the header for the `JSON` file, in which there are useful informations about the mod.
- `"name"`: change it to your mod name. It wouldn't be translated.
- `"id"`: change it to your mod id. With that ID your mod would register by this ID.
- `"iconPath"`: this isn't needed, but if you want your mod to have an icon, change it to your path to your icon.
- `"description"`: change it to your mod description.
- `"version"`: it's your mod version.
- `"dependencies"`: in this, you can add all the mod dependencies you want. Here's the formatting for this:
```json
"dependencies": {
  "mod-id": "version"
}
```