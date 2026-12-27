# Batman: Arkham City GOTY for iPhone and iPad · Build your own IPA

Build **Batman: Arkham City Game of the Year Edition** (Xbox 360) as a native iOS app from your own disc. GitHub supplies the Mac, so you can start the build from a phone. No emulator and no JIT.

**[Open the phone build guide](https://ibuhs.github.io/xbox360-ipa/#BatmanACiOS)** · [Create a private copy](https://github.com/ibuhs/xbox360-ipa/generate) · [Arkham City GOTY on PortLibrary](https://portlibrary.com/port/batman-arkham-city-goty-ios/)

The port is the work of [ibuhs](https://github.com/ibuhs/BatmanACiOS). This repository is the [xbox360-ipa](https://github.com/ibuhs/xbox360-ipa) builder with Arkham City already selected. The game files have to come from a disc you own.

## What you need

- A free GitHub account
- Your Xbox 360 Disc 1 as a full, unpacked ISO image
- An iPhone or iPad on iOS or iPadOS 26 or later, which the Metal renderer needs
- Your own signing or sideloading tool

| Disc | Media ID | Version | Used for |
| --- | --- | --- | --- |
| Disc 1 | `5D278B66` | 0.0.0.11 | `default.xex` for the build, and the ISO to play |
| Disc 2, optional | `69B8A24F` | 0.0.0.11 | The Game of the Year add-ons |

Other revisions are refused, because the files are checked by SHA-256.

## Build

1. **Create a private copy.** Make a new repository from the [builder template](https://github.com/ibuhs/xbox360-ipa/generate) and choose **Private**. The build does not run in a public repository.
2. **Prepare the game.** In your copy, open **Actions → 1. Prepare game → Run workflow** and enter `BatmanACiOS`. This imports the port and creates a draft release.
3. **Get `default.xex`.** Open the [phone build guide](https://ibuhs.github.io/xbox360-ipa/#BatmanACiOS), tap **Choose ISO from Files** and pick your Disc 1 image. The page reads the image on your device and does not upload it. Keep the file name.
4. **Start the build.** In your copy, open **Releases** and edit the `game-input` draft. Attach `default.xex` in the **Attach binaries** box and wait until the upload has finished. Then choose **Publish release**. The build starts by itself.
5. **Download your IPA.** Open **Actions → 2. Build unsigned IPA**, select the finished run and download **unsigned-ipa** under **Artifacts** within three days. Unzip it once.

Our own run took just under three minutes. macOS runners use up the included Actions allowance faster than Linux ones, so check your [Actions billing](https://docs.github.com/en/billing/concepts/product-billing/github-actions) first.

## Install and play

1. Sign the IPA and install it.
2. Copy your Disc 1 image into the app's Documents folder with this exact name: `Batman - Arkham City.iso`
3. Open **Batman: Arkham City** from the Home Screen.

Use a gamepad if you can. The touch controls work too: tap **Layout** to move the buttons.

### Add the Game of the Year content (optional)

Disc 2 holds Catwoman, Harley Quinn's Revenge, The Arkham Bundle, the Challenge Map Pack and the Batman Inc. suit, about 1.6 GB.

1. On a computer with Python, copy the five files off your Disc 2 image with the port's [extraction script](https://github.com/ibuhs/BatmanACiOS/blob/main/tools/extract_dlc.py).
2. Put them in a folder named `DLC` inside the app's Documents folder.
3. Open the game. The first launch installs them and deletes the copies.

Without them, the game asks for Disc 2 at the start. You can skip that screen.

## Status

These are the results ibuhs reports for the port, which is experimental. A build made on GitHub may behave differently.

| Area | State |
| --- | --- |
| Story | On a Mac, from a new game to the first street fight, about 17 minutes. Not tried further, and not on a phone |
| Add-ons | One Catwoman episode played on a Mac and an iPhone Duo. The others have not been tried |
| Frame rate | 28.5 to 30 FPS on an iPhone Duo in the menus and the Catwoman episode. The game's cap is 30 |
| Saves | A save was loaded again in the next session on a Mac. Not tried on a phone |
| Heat | One game thread keeps a processor core almost fully busy the whole time |

To break free from the chair in the opening, rock the left stick slowly from side to side. Quick flicks do not register. The [port's own README](port/README.md) covers controls, settings, performance and technical details.

## If something goes wrong

| Problem | What to do |
| --- | --- |
| "Missing default.xex" in the guide | Choose the full ISO, not an extracted folder |
| "Different game revision" | Compare the media ID of your disc with the table above |
| "no assets to download" in the build log | The release was published before the upload had finished. Check that `default.xex` is listed under the release, then choose **Re-run jobs** |
| No build after publishing | Check that your copy is private, then run **2. Build unsigned IPA** on `main` |
| The build stops at the file check | Attach `default.xex` to the `game-input` release with its original name, then run the build again |

## Keep game files private

`default.xex` and the finished IPA contain the game's code. Keep them in your private copy, and never attach them to a public repository, an issue or a chat.

## Credits

- Port and builder: [ibuhs](https://github.com/ibuhs)
- Recompilation: [ReXGlue](https://github.com/rexglue/rexglue-sdk)
- Metal renderer: based on XeniOS and Xenia

The imported files keep their original notices. Batman: Arkham City and all related names and characters belong to their respective owners. This project is not affiliated with them, Microsoft or Apple.
