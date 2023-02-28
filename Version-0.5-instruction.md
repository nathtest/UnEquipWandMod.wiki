Currently, you must wait for your character to automatically unequip their wand,

This mod adds a hotkey, set by default to F6, that allows to instantly unequip wand.


As requested it also adds :

* F7 : Equip/Unequip hood
* CTRL+F1 : Equip/Unequip head gear
* CTRL+F2 : Equip/Unequip outfit gear
* CTRL+F3 : Equip/Unequip back gear
* CTRL+F4 : Equip/Unequip neck gear
* CTRL+F5 : Equip/Unequip hand gear
* CTRL+F6 : Equip/Unequip face gear

How to change hotkey:

* - Open file Hogwarts Legacy\Phoenix\Binaries\Win64\Mods\UnEquipWandMod\Scripts\main.lua in a text editor.
* - Change key in function RegisterKeyBind (RegisterKeyBind(Key.F6, function()) by your desired key ([Table key](https://github.com/UE4SS-RE/RE-UE4SS/wiki/Table-Key))

Requirements :

* - Install ue4ss by extracting [UE4SS_Xinput_v2.3.1.zip](https://github.com/UE4SS-RE/RE-UE4SS/releases/download/v2.3.1-Hotfix/UE4SS_Xinput_v2.3.1.zip) (or try latest [Dev Release](https://github.com/razor950/RE-UE4SS/releases/tag/nightly)﻿ version should fix random crashes) in Hogwarts Legacy\Phoenix\Binaries\Win64
* - Extract mod archive in Hogwarts Legacy\Phoenix\Binaries\Win64\Mods folder
* - add UnEquipWandMod : 1 to your mods.txt (no longer needed in 0.2 version of the mod)


UE4SS installation details : [UE4SS-install-troubleshooting-for-H.L](https://github.com/nathtest/UnEquipWandMod/wiki/UE4SS-install-troubleshooting-for-H.L)

Github : https://github.com/nathtest/UnEquipWandMod

Thanks Hogward legacy modding discord and Narkon for info

Thanks to [Doreth](https://forums.nexusmods.com/index.php?/user/3618439-doreth/) to support the lua version of this mod after changing to blueprint modding