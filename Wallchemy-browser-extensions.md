# Before Starting

Ensure you have `wallchemy` [installed](https://github.com/davenicholson-xyz/wallchemy/wiki/Installation) and working. Once up and running start the wallchemy background daemon by running

```sh
wallchemy -daemon
```

This will start the background daemon process listening on the default port of `2388`. If you require a different port you can use the flag `-port 1234` with the new port.

---


# Installation

The extension can be installed from the [Chrome web store](https://chromewebstore.google.com/detail/wallchemy-helper/iegfdnonehdmlnmldgkekhmoiplkokbd) or the [Firefox Add-Ons](https://chromewebstore.google.com/detail/wallchemy-helper/iegfdnonehdmlnmldgkekhmoiplkokbd)

---

# Usage

Head over to [wallhaven.cc](https://wallhaven.cc) and start browsing. Hovering thumbnails will reveal a  ![thumb button](https://github.com/davenicholson-xyz/wallchemy/blob/main/images/thumb_button.png?raw=true)  button. Click to change your wallpaper. 

Also the full image page will show a  ![page button](https://github.com/davenicholson-xyz/wallchemy/blob/main/images/page_button.png?raw=true) 
 button on the left hand sidebar. 

## Settings

If you needed to use a different port setting other than the default `2388` when starting the background daemon you can change the port in the settings page of the extension popup window.

In order to access NSFW images an API key must be present in your `config.yml` for wallchemy. You can find configuration detail [here](https://github.com/davenicholson-xyz/wallchemy?tab=readme-ov-file#configuration)