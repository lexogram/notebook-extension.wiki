When the extension is enabled, the following scripts are loaded in the given order:

1. lexogram.js
2. manager.js
3. tab_tracker.js
4. text_tracker.js
5. popup.js
6. background.js

# lexogram.js
  - Creates a global window.lexogram object which allows other scripts to declare their constructors, so that objects can be created from a call to these constructors from anywhere.
  - Also contains some author-time utility methods

# manager.js
  - Currently a stub
  - Provides a listener for `chrome.runtime.onMessage` which prints the arguments of the call to the console

# tab_tracker.js
  - Provides listeners for
    - `chrome.tabs.onCreated`
    - `chrome.tabs.onActivated`
    - `chrome.tabs.onUpdated`
    - `chrome.tabs.onRemoved`
  - Creates an `open_tabs` array of `tab.id`s in the order that provided by `chrome.tabs.query()`
  - Creates a `url_map` to link the `tab.id`s to their `tab.url`s
  - Sets `activeTab` to the id of the currently active tab
  - When a tab is opened or re-activated, sends a `getFullText` request to the tab using `chrome.tabs.sendMessage()`, then forwards the response to `tellNotebook` in popup.js, to show the text in the Popup window.
  