<img src="screenshots/icon-512.png" width="96" alt="">

# Herbal

A small offline book of herbs for tea. For the [Mudita Kompakt](https://mudita.com/products/kompakt/) and other E Ink devices with Android 12 or later.

| | | | |
|---|---|---|---|
| ![The herbs](screenshots/1-herbs.png) | ![Chamomile](screenshots/2-chamomile.png) | ![The finder](screenshots/3-finder-sleep.png) | ![The journal](screenshots/4-journal.png) |

## Features

- **Herbs A to Z:** traditional uses, what the research says, preparation, cautions and sources.
- **Finder:** herbs traditionally used for sleep, calm, colds and other everyday needs.
- **Warnings:** serious cautions are marked, and unsafe herbs say not to take them.
- **Brew timer:** steep times for each herb, ringing even with the screen off.
- **Journal:** what you brewed, how long, a few words and a rating.
- **Cupboard:** what you have, and what is running out.
- **Keep a copy:** save your journal and cupboard to a file and read it back.

Everything it does, in detail: [the guide](docs/GUIDE.md).

## Good to know

- **This is a reference book, not medical advice.** It cannot tell you that an herb is safe for you.
- Herbs interact with medicines and can harm some people, in pregnancy and while nursing especially. If you take any medicine, are pregnant or nursing, or are unwell, ask your doctor, midwife or pharmacist first, and see a doctor for anything serious or lasting.

## Install

Download [yakuso.apk](https://github.com/wanderwildwood/yakuso/releases/latest/download/yakuso.apk) and open it on the phone. For updates, use [InkWell](https://github.com/kongeskog/inkwell) or [Obtainium](https://github.com/ImranR98/Obtainium).

## Privacy

It has no internet permission, so nothing you do in it leaves the phone unless you save a copy. The full list is in the [privacy policy](PRIVACY.md).

## Building

```
./gradlew assembleRelease
```

Without a signing key of your own in `signing/`, the APK comes out unsigned.

## Credits and license

Herb text is written from the US [National Center for Complementary and Integrative Health](https://www.nccih.nih.gov/health/herbsataglance), LiverTox, LactMed and the Food and Drug Administration (public domain), with some from English Wikipedia (CC BY-SA 4.0) and four open-access journal articles (CC BY 3.0 and 4.0). Each herb lists its sources. Interface with Mudita's [MMD](https://github.com/mudita/MMD).

The code is [GPL-3.0-only](LICENSE); the adapted herb text keeps the licenses above. Questions and ideas: [Discord](https://discord.gg/UMW8yJg7dQ).
