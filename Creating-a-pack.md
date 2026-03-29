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

# Block Registry
To register a block, make another folder in your pack folder, called `data`. In it add a folder, called `blocks`. In this folder you can add your own blocks. Here's a template:
```json
{
  "id": "blockName",
  "withItem": true,
  "type": "normal",
  "properties": {}
}
```
I'll go with detail, what every key does:
- `"id"`: it's your block id, so if you use `/setblock` or `/give` command, it would be your block name.
- `"withItem"`: it's a boolean for creating an item for your block. If you set it to `false`, then you wouldn't can use the `/give` command, or add your block to a creative mode tab.
- `"type"`: it's your block type. You can change it to these:
  - `"normal"`: it would be a normal block
  - `"stair"`: it would be a new type of stairs.
  - `"slab"` or `"stairs"`: it would be a new slab.
- There are also different block types:
  - `"air"`: it makes a new air block.
  - `"amethyst"`: it makes walking on it chime.
  - `"anvil"`: it makes a new anvil type.
- You can add your own block types with making an addon for this mod. Here's the path for the block types list:
 `midvightmirage.payload.client.handler.pack.block.BlockReader.blockTypes`
- `"properties"`: this tag is work in progress. For now, it only has one property:
  - `"noOcclusion"`: a boolean property, that makes, so block has no [Ambient Occlusion](https://en.wikipedia.org/wiki/Ambient_occlusion)