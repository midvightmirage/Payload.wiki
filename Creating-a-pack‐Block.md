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