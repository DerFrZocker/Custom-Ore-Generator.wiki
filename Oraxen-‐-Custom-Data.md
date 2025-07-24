# Oraxen Custom Data

The `ORAXEN` custom data allows you to generate custom blocks defined by the Oraxen plugin. This enables seamless integration with your existing Oraxen custom content.

*   **Name**: `ORAXEN`
*   **Type**: String
*   **Applicable Materials**: Any material that can be replaced by an Oraxen custom block (often `NOTE_BLOCK` or `BARRIER`, depending on Oraxen's configuration).
*   **Requirements**: This custom data requires the [Oraxen plugin](https://www.spigotmc.org/resources/%E2%98%84%EF%B8%8F-oraxen-custom-items-blocks-emotes-furniture-resourcepack-and-gui-1-18-1-21-5.72448/) to be installed on your server.

## Usage

To set the `ORAXEN` custom data, you provide the Oraxen ID of the custom block you wish to generate. This ID is defined within your Oraxen configuration.

## Example

To generate a custom Oraxen block with the ID `my_custom_oraxen_block`:

```
/oregen set customdata my_oraxen_ore ORAXEN "my_custom_oraxen_block"
```