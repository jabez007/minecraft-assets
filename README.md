# minecraft-assets

This repository provides Minecraft Java Edition textures, block models, block states and JSON texture indexes. See [`data/`](data/) for all supported versions, including [26.1](data/26.1/) and [26.3](data/26.3/).

Generated using [image_names.js](https://github.com/PrismarineJS/minecraft-jar-extractor/blob/master/image_names.js).

In 26.3, `blocks_textures.json` and `items_textures.json` use the archive's `blocks/` and `items/` directories. For multipart blocks and composite items, the indexes give one representative texture. Use `blocks_states.json` and `blocks_models.json` for the full block definitions.

## Automated Updates

This repository supports automated updates via workflow dispatch. When a new Minecraft version is released, the assets can be automatically generated and a pull request created by triggering the `handle-mcdata-update` workflow with the new version number.

## Wrappers

Minecraft-assets is language independent, you can use it with these language specific modules :

| Wrapper name | Language |
| --- | --- |
| [node-minecraft-assets](https://github.com/rom1504/node-minecraft-assets) | Node.js |

## Data in `common/`

| File name | Description |
| --- | --- |
| `pre_flattening_texturepack_mappings` | Data used by minecraft to decide which texture to use from an item name and legacy metadata as a number |
| `legacy_texturepack_mappings.json` | Data used by minecraft to convert old resourcepacks to use the new item naming |
