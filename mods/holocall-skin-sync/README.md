# Holocall Skin Sync

Bring your desktop skin and layered accessories into Capri’s built-in Holocall window. Change outfits mid-call and watch Capri listen, think and reply with the animations your skin supports.

- Kind: code mod
- Made by: ducmanhletruong
- Version: 2.2.0
- Requires: [Capri Desktop](https://github.com/lachydotmcg/capri-desktop) for Windows 1.0.3 or later (tested through 1.0.5)

![Holocall Skin Sync cover showing a galaxy hairstyle, halo and wave-pattern outfit](preview.png)

## Install

1. Open [holocall-skin-sync.capri-code](holocall-skin-sync.capri-code) and click **Download raw file** on GitHub.
2. Open Capri’s Mainframe with **Ctrl + Alt + M**. Choose **Mods → Import Mod** and select the downloaded file.
3. Review Capri’s code prompt and enable the mod. Turn on a desktop skin, then open Holocall. Sync starts automatically. You can keep using the usual call controls.

## Follow the desktop or pin an outfit

Open **Mods → Holocall Skin Sync → Options**. Use **Language** to switch between **English** (default), **Русский**, **Español**, **Français** and **Tiếng Việt**. Changes take effect immediately and are saved for this mod only. The built-in call controls keep their original language.

| Option | What it does |
| --- | --- |
| **Auto-detect skin** | On by default. Turn it off while wearing an outfit to pin the entire stack for calls. Turn it back on to follow your desktop. |
| **Show compatible accessories** | Draws matching layers in Capri’s order. If hair covers an accessory, turn that accessory off and back on in Capri to move it to the top. |
| **Lip sync** | Uses matching mouth frames or a speaking animation when available. Static skins can still show motion and status effects. |

If no skin is active, the mod uses your saved outfit, if available, or the original Holocall artwork. Disabling the mod restores the original window artwork.

## After a Capri update

Leave the mod enabled. When Capri starts, Skin Sync checks the installed CapriCore version and the Holocall interfaces it uses. Compatible updates work automatically without reimporting the mod. If a required check fails, Skin Sync logs the failure and leaves the original portrait in place. A breaking change may require importing a newer mod from this page.

## Compatibility and privacy

Layers need matching sprite dimensions for each pose. When a gesture would drop an accessory, the mod can keep the current pose instead. The cover is an illustration. Skins are installed separately.

The mod declares the `skins` permission. It uses reflection to read Capri’s call state, speech timing and captions and to replace the portrait in memory. It does not open the microphone, save conversations or make network requests.

Capri Desktop is by [Lachy](https://github.com/lachydotmcg). The illustrated outfit draws on [Kyoto Rain](../kyoto-rain) by Avery and [Galaxy Hair: Nebula](../galaxy-hair-nebula), [Cat Ears](../cat-ears) and [Halo](../halo) by Issei.
