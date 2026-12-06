<div align="center">

<img src=".github/readme/banner.png" alt="Capri Mods: make one in Capri, publish it in one click. No GitHub account, and every mod is checked for malware" width="100%">

**Skins, companions, code, skills and plug-ins for [Capri](https://github.com/lachydotmcg/capri-desktop), the desktop companion.**<br>
Find one you like, or make your own and share it in one click.

<a href="https://github.com/lachydotmcg/capri-desktop/releases/latest/download/Capri-Setup.exe"><img src="https://img.shields.io/badge/Get%20Capri-ff2a6d?style=for-the-badge" alt="Get Capri"></a>
<a href="#make-a-mod-in-one-click"><img src="https://img.shields.io/badge/Make%20a%20mod-05d9e8?style=for-the-badge" alt="Make a mod"></a>
<a href="https://discord.gg/capridesktop"><img src="https://img.shields.io/badge/Discord-join%20us-5865F2?logo=discord&logoColor=white&style=for-the-badge" alt="Discord"></a>

</div>

## Make a mod in one click

<p align="center"><img src=".github/readme/publish.png" alt="Capri's MODS tab with a PUBLISH button on an installed skin, next to the Publish mod window with Submit to Marketplace" width="820"></p>

No code, no git and no GitHub account.

1. **Make it in Capri.** Open her Mainframe (Ctrl + Alt + M) and go to the MODS tab:
   - **HAIR, ACCENTS, EYES, EDGES** and **BODY** recolour her
   - **COMPANION** turns one drawing into a whole companion, with a name, a personality, greetings and a voice
   - **ANIMATIONS** edits her frames or adds new moves, then wears them as a skin
2. **Press PUBLISH** on your mod
3. **Add your name, a line and a picture,** then press **Submit to Marketplace**

That's it. Capri opens a pull request here for you, the mod check reads it, and once it's in, everyone can install it from **Browse mods**. Publishing needs Capri 1.0.1 or newer on Windows.

<p align="center">
  <img src=".github/readme/companion-maker.png" alt="Capri's companion maker: a drawn forest creature named Bramble, with the Cosy night owl personality, three greetings and a free voice" width="560">
  <br><sub>The companion maker. One drawing in, a companion out.</sub>
</p>

## Popular right now

<table>
  <tr>
    <td width="25%" align="center"><a href="mods/startup-intros"><img src="mods/startup-intros/preview.png" alt="Startup Intros"></a><br><b>Startup Intros</b><br><sub>Code · by Vocyn</sub></td>
    <td width="25%" align="center"><a href="mods/maid-suit"><img src="mods/maid-suit/preview.png" alt="Maid Suit"></a><br><b>Maid Suit</b><br><sub>Skin · by Vocyn</sub></td>
    <td width="25%" align="center"><a href="mods/holocall"><img src="mods/holocall/preview.png" alt="Holocall"></a><br><b>Holocall</b><br><sub>Code · by Issei</sub></td>
    <td width="25%" align="center"><a href="mods/sandevistan"><img src="mods/sandevistan/preview.png" alt="Sandevistan for Capri"></a><br><b>Sandevistan</b><br><sub>Code · by Mirit0</sub></td>
  </tr>
  <tr>
    <td width="25%" align="center"><a href="mods/aurora-borealis"><img src="mods/aurora-borealis/preview.png" alt="Aurora Borealis"></a><br><b>Aurora Borealis</b><br><sub>Skin · by Vocyn</sub></td>
    <td width="25%" align="center"><a href="mods/desktop-weather"><img src="mods/desktop-weather/preview.png" alt="Desktop Weather"></a><br><b>Desktop Weather</b><br><sub>Code · by Issei</sub></td>
    <td width="25%" align="center"><a href="mods/capri-bezel-led"><img src="mods/capri-bezel-led/preview.png" alt="Capri Bezel LED"></a><br><b>Capri Bezel LED</b><br><sub>Code · by Dominik20074</sub></td>
    <td width="25%" align="center"><a href="mods/capriplus-lyrics"><img src="mods/capriplus-lyrics/preview.png" alt="Capri+ Lyrics"></a><br><b>Capri+ Lyrics</b><br><sub>Code · by i3box</sub></td>
  </tr>
</table>

<p align="center"><sub>110+ mods from 20 makers, and over 190,000 downloads. <a href="mods">See them all</a>.</sub></p>

## Get a mod

In Capri, open the MODS tab and press **BROWSE MODS**. Every mod here is listed with previews, downloads and ratings, and **Install** turns one on. You can also download a mod file from here and use **IMPORT MOD**.

## Kinds of mod

| Kind | File | What it does |
| --- | --- | --- |
| **Skins** | `.capri-skin` | A zip of pictures that change how she looks. Skins stack, so cat ears go over any outfit |
| **Settings mods** | `.capri-mod` | Extra names, colours and other settings |
| **Code mods** | `.capri-code` | C# that Capri compiles and runs. Code mods can do anything on your PC, so Capri asks before running one |
| **Skills** | `.capri-skill` | Know-how for a game, like what to build and when. She follows it whenever she plays that game |
| **Companion packs** | `.capri-companion` | A companion of your own, with its own name, personality, voice and art, on instead of Capri until you turn it off. No code, and her safety lines always apply |
| **Plug-ins** | `.capri-plugin` | A zip in Claude's plug-in layout, with MCP servers that give her tools and `SKILL.md` skills. Capri shows what its servers run and asks before they start |

## Other ways to share

<details>
<summary><b>With your own GitHub account</b>, for verified author credit</summary>

1. Fork this repo.
2. Add a folder under `mods/` named after your mod. Put in the mod file and a short `README.md` that says what it does. Your GitHub username goes on it as the author. Add a `- Made by:` line if you'd like a different name.
3. Add a picture called `preview.png`, around 16:9, if you have one. That picture is what people see in Capri's mods window. Mods without one get a default picture.
4. Open a pull request.

Code mods can be up to 1 MB. If yours downloads extra files, like games or translations, write each file's SHA-256 in the mod and refuse any file that doesn't match. Then changing those files means a new mod version, and it's read like any other.

</details>

<details>
<summary><b>With the Submit a mod form</b>, no git needed</summary>

Fill in the [Submit a mod](https://github.com/lachydotmcg/capri-mods/issues/new?template=submit-mod.yml) form and drag your mod file in, zipped first. A skin or plug-in can just be renamed to end in `.zip`. A pull request gets opened for you, with your GitHub username as the author, and it's read like any other mod before it goes up. To change something, edit your issue.

</details>

## What the mod check looks for

Every pull request that touches `mods/` gets the same checks Capri itself makes, and the run's summary page lists what it found.

<details>
<summary><b>Hard rules</b>: a mod that trips one can't be listed</summary>

- A code mod over 1 MB.
- A code mod that hides its code: it unpacks or decrypts text and also loads code while it runs, so what you can read isn't what would run.
- A plug-in that isn't a plain zip in Claude's plug-in layout: over 1 MB, more than 400 files, over 8 MB unpacked, any file over 4 MB, file names that point outside the zip, links, or the same name twice.
- A plug-in Capri would refuse, or read differently from how it looks: broken JSON or a setting written twice, a permission Capri doesn't know, more than 4 servers, server settings in the wrong shape, more than 20 skills or one over 64 KB, or nothing she can use.
- A plug-in file that isn't named after its plug-in, like `my-tools.capri-plugin` for a plug-in named My Tools, or one that would replace a plug-in she comes with (Email, Notion or Linear).
- A plug-in whose server starts with an encoded PowerShell command, downloads something and runs it, or unpacks something hidden and runs it.
- A plug-in that runs `npx`, `bunx`, `pnpx` or `uvx` without a pinned version, so what runs can't change after it's read.
- A key written into any file of the mod.
- A link in a mod folder, instead of the file itself.

</details>

<details>
<summary><b>Flags</b>: listed for the person reading the pull request</summary>

What a code mod can reach (programs, the network, Windows, the keyboard, what Capri is told), the sites it contacts, code that's hard to read, reaching into Capri's own settings folder, plug-ins that pass secret-looking settings through from your environment, servers Capri would leave out, and servers that use Capri's own tools.

</details>

To run it yourself: `python3 tools/check-mods.py my-mod-folder`.

## Stay safe

- Install mods from here, or from people you trust.
- This Capri lives at [capriai.app](https://capriai.app) and on [its GitHub releases](https://github.com/lachydotmcg/capri-desktop/releases). Each release has a `SHA256SUMS.txt` to check your download against.

Questions? Ask on the [Capri Discord](https://discord.gg/capridesktop).
