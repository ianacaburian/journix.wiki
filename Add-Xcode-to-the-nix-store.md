## Why?
- Build time dependencies such as juce requires Apple SDK.

## How?
- Adding `darwin.xcode_14_1` from nixpkgs produces the following message that advises how to add Xcode to the nix store.
```
warning: The interpretation of store paths arguments ending in `.drv` recently changed. If this command is now failing try again with '/nix/store/jnzh8v3icls1yxjiviv2wngngx4d48jm-Xcode.app.drv^*'

***
Unfortunately, we cannot download Xcode.app automatically.
Please go to https://developer.apple.com/services-account/download?path=/Developer_Tools/Xcode_14.1/Xcode_14.1.xip
to download it yourself, and add it to the Nix store by running the following commands.
Note: download (~ 5GB), extraction and storing of Xcode will take a while

open -W Xcode_14.1.xip
rm -rf Xcode_14.1.xip

nix-store --add-fixed --recursive sha256 Xcode.app
rm -rf Xcode.app

***
```