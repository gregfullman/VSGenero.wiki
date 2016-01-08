Overview
------
VSGenero includes a "context-sensitive" mode for Intellisense auto-completion. This mode tries to determine the code context where you're typing, and displays a list of completions that make sense in that context. The context engine is driven by the context map, a set of rules that define how the completion list is populated. Prior to version 0.9.7.5, the context map was hardcoded within VSGenero, which meant updates to the map would only be received by the end-user when a new release was made available and downloaded.

In version 0.9.7.5, I converted the context map to a XML file that lives in the VSGenero extension folder. This allows for the user to add new context rules and update the context map with the latest map, without having to install a new version of VSGenero.



