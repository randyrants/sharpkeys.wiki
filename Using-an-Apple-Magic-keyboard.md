You can try these mappings when using an [Apple Magic Keyboard (with numpad)](https://www.apple.com/shop/product/MQ052LL/A/magic-keyboard-with-numeric-keypad-us-english?fnode=56):

![Screenshot](https://user-images.githubusercontent.com/607888/34587789-156f0370-f1aa-11e7-82db-7dd3ed239cc4.png)

This is the registry data:

    Windows Registry Editor Version 5.00

    [HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\Keyboard Layout]
    "Scancode Map"=hex:00,00,00,00,00,00,00,00,0c,00,00,00,37,e0,64,00,46,00,65,00,\
      20,e0,67,00,6a,e0,68,00,2e,e0,69,00,30,e0,6a,00,45,00,45,e0,5b,e0,38,00,38,\
      00,5b,e0,5c,e0,38,e0,38,e0,5c,e0,00,00,00,00

Save the above in a `.reg` file (e.g. "apple_keyboard.reg" for example), double-click the file, allow it to be imported. Log off and back on (you _may_ need to reboot) and you're set!

This maps:

* <kbd>F13</kbd> -> <kbd>PrtScr</kbd>
* <kbd>F14</kbd> -> <kbd>Scroll Lock</kbd>
* <kbd>F15</kbd> -> [Sorry, can't map to <kbd>break</kbd>](https://stackoverflow.com/a/38850436/215042)
* <kbd>F16</kbd> -> <kbd>(Un)Mute</kbd>
* <kbd>F17</kbd> -> <kbd>Web: Back</kbd>
* <kbd>F18</kbd> -> <kbd>Volume Down</kbd>
* <kbd>F19</kbd> -> <kbd>Volume Up</kbd>
* <kbd>Clear</kbd> -> <kbd>NumLock</kbd>
* <kbd>Left Option</kbd> -> <kbd>Left Windows</kbd>
* <kbd>Left Command</kbd> -> <kbd>Left Alt</kbd>
* <kbd>Right Option</kbd> -> <kbd>Right Windows</kbd>
* <kbd>Right Command</kbd> -> <kbd>Right Alt</kbd>

Unfortunately the <kbd>⏏</kbd> key (between <kbd>F12</kbd> and <kbd>F13</kbd>) and the <kbd>fn</kbd> button cannot be mapped† (the latter would be mapped to <kbd>insert</kbd>).

Tip: combine the above settings with [Tray Status Pro](https://www.traystatus.com/) to show the numlock and caps-lock states (can also do scroll-lock). 

The [menu key](https://user-images.githubusercontent.com/607888/34588637-54b4a9dc-f1ae-11e7-9726-48812fcfbe70.png) is missing on the Apple Magic Keyboard so it's not mapped in the above (maybe possible to use <kbd>F17</kbd> for; but haven't figured out the codes (yet)). The rest works as expected.

---
<sup>†I have found some useful / hopeful information [here](http://1428systems.com/uncategorized/making-apple-aluminum-keyboard-work-under-windows/) but haven't got it working yet; the process will need to be 'customized' or 'updated' to the latest standings. For example: the registry key mentioned is no longer in `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\KeyMagic\` but in `Computer\HKEY_CURRENT_USER\Software\Apple Inc.\Apple Keyboard Support\`. The latest (as far as I'm aware) BootCamp software can be found [here](http://support.apple.com/downloads/DL1837/en_US/bootcamp5.1.5769.zip) and it's easy to extract only `BootCamp.msi` and `AppleKeyboardInstaller64.exe`. You can then run `Bootcamp.msi` (from an elevated prompt or by "Run as Administrator") and if you only extracted the Keyboard Installer it won't install anything else. The registry key will be there but changing the value mentioned (`OSXFnBehavior`) to `0` doesn't make the <kbd>fn</kbd> work (yet). I will try to find a solution from time-to-time when I have some spare time to tinker with this. But don't ask me for any progress. If it's not mentioned here it there won't be any.</sup>

Based on [#64](../issues/64)