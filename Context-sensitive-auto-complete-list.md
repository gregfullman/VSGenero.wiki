Overview
------
VSGenero includes a "context-sensitive" mode for Intellisense auto-completion. This mode tries to determine the code context where you're typing, and displays a list of completions that make sense in that context. The context engine is driven by the context map, a set of rules that define how the completion list is populated. Prior to version 0.9.7.5, the context map was hardcoded within VSGenero, which meant updates to the map would only be received by the end-user when a new release was made available and downloaded.

In version 0.9.7.5, I converted the context map to a XML file that lives in the VSGenero extension folder. This allows for the user to add new context rules and update the context map with the latest map, without having to install a new version of VSGenero.

### Getting the latest map
To get the latest context map, (within Visual Studio) open Tools -> Options..., and then go to Text Editor -> Genero4GL -> Intellisense. You should see this screen:

![alt text](https://raw.githubusercontent.com/gregfullman/VSGenero/master/wiki_images/VSGenero_IntellisenseOptions.png)

Click "Download latest contexts". This will download the latest context map from Github and update the map in Visual Studio. **Note:** You may not receive the latest context map if it was only updated in the last couple hours. The map is provided via [GitCDN](https://gitcdn.xyz/), which can take a few hours to cache the latest content. If you are in dire need of a new update and are not receiving it via this method, you can always download the raw file directly from my Github, here: <https://github.com/gregfullman/VSGenero/blob/master/VSGenero/CompletionContexts.xml>.

### Modifying the current map
To update the current context map, you must first find the VSGenero extension folder. In C:\Users\{*user_name*}\AppData\Local\Microsoft\VisualStudio\{*12.0 or 14.0*}\Extensions, there will be several folders with random names. Find the folder that contains the CompletionContexts.xml file.

The CompletionContexts.xml file follows the CompletionContextSchema, found here: <https://github.com/gregfullman/VSGenero/blob/master/VSGenero/CompletionContextSchema.xsd>. To ensure any edits to the CompletionContexts.xml file are valid, please use this schema for validation.

For details and an example of modifying the context map, see [Details](#Details).

After you're done making changes, open Tools -> Options..., and then go to Text Editor -> Genero4GL -> Intellisense. Click "Reload completion contexts". The latest changes should now be loaded into Visual Studio. If you're confident that your changes work correctly and you'd like to contribute your changes to the VSGenero project, create a Pull Request to submit your change(s) for review.

### Details
TODO