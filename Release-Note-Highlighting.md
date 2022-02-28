When selecting a RRF release, the plugin will scan you config.g and current hardware configuration and attempt to highlight areas in the release notes that may impact your current configuration.  Items in red indicate a match to a g code found in the config.g, items in blue are matches to you current hardware. Purple is used to indicate that both types of matches are found within the release note/release note section. RRF release notes are displayed in expanding section panels, to enable easy traversal.  
  
![Release Note Highlighting](https://github.com/MintyTrebor/ReleaseMgr/blob/main/images/ReleaseNoteHighlighting.png)  
  
### Important
The plugin is not intelligent and its ability to match is based on how the release notes are formatted, and its ability to find matches based on your current configuration. Matches are not contextual, and the information highlighted may only be a small part of a larger change. _**YOU**_ are responsible for evaluating the impact of these changes in the context of the full release details. _**DO NOT ASSUME**_ that the plugin is giving you the "_green light_" to upgrade under any circumstances.  
  
ReleaseMgr is currently unable to distinguish between active and commented out g-code in config.g