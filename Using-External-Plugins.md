Using actions from external plugins is the same, as tracking and reusing IDE actions.
As an example, let's create a mapping that will toggle case of the word under caret using the [CamelCase plugin](https://plugins.jetbrains.com/plugin/7160-camelcase) when you press `!`.
### Steps to make this mapping:
1. Install the plugin via Marketplace
2. Enable action tracking. You can enable it by one of the following ways:
    * Execute `:set trackactionids` ex command or just `:set tai`
    * Open the "Find actions" window by pressing `Ctrl-Shift-A` and search for "Track Action Ids" to find the toggle that enables and disables action tracking
3. Execute the plugin action the way intended by plugin author "See Edit menu or use ⇧ + ⌥ + U / Shift + Alt + U" or just find the `Toggle Camel Case` action in the "Find actions" window (`Ctrl-Shift-A`)
If you action tracking is on, you will see this notification in your right bottom corner:
![](https://i.ibb.co/2KnQK3L/Mar03-142801.png)
4. Copy action id from the notification and add the following mapping to your .ideavimrc
```
map ! <Action>(de.netnexus.CamelCasePlugin.ToggleCamelCase)
```