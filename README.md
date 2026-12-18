# Earbud EQ

Cuts painful frequencies **only while one chosen pair of Bluetooth headphones is connected**
(set up for the Tonemac N18). Other headphones and the speaker are untouched.

## Download
Get the latest `EarbudEQ-<version>.apk` from **[Releases](https://github.com/AudioFanMan/earbud-eq/releases/latest)**.

## Install
1. Open the APK on the phone and tap it. Allow "Install unknown apps" for your browser or file app when asked.
   Updates install over the old version and keep your settings.
2. Open **Earbud EQ**, allow Bluetooth ("Nearby devices") and notifications.
3. If the N18 is paired it is picked automatically; otherwise tap *Choose headphones…*.

## Enter the cuts
One per line: `frequency  cut-in-dB  [slope]`

    16k -2             cut 16 kHz by 2 dB (default slope)
    4k -3 very narrow  very steep: only right around 4 kHz (~1/6 octave)
    3.5k -4 narrow     steep: nearby frequencies barely touched (~1/3 octave)
    8k -3 wide         gentle: spreads to neighbours (~1.5 octaves)
    6k -3 0.5          slope as a width in octaves, 0.1–4 (smaller = steeper)

Cuts only, at most -12 dB each. `#` starts a note. Tap **Save**; changes apply immediately.

## On/off
- Home screen: long-press empty space → Widgets → Earbud EQ (1×1 switch).
- Quick panel: swipe down twice → edit (pencil) → drag in "Earbud EQ".

## Samsung tips
- Settings → Apps → Earbud EQ → Battery → **Unrestricted**, so One UI doesn't put it to sleep.
- If you hear no difference: turn off Dolby Atmos, or set *Method* to "Music apps only".

## Troubleshooting
The **Bluetooth details** panel at the bottom of the app shows what the phone reports
(audio outputs, connections, paired devices). The **Test** checkbox applies the cuts even
when the earbuds aren't detected, to check the sound change itself.

## Build
Needs the Android SDK (`local.properties` with `sdk.dir=...`, or `ANDROID_HOME`).

    ./gradlew testDebugUnitTest      # unit tests
    ./gradlew assembleDebug          # debug APK

Signed release (the key is kept outside the repository):

    SIGNING_KEYSTORE=/path/earbudeq-release.p12 SIGNING_KEY_ALIAS=earbudeq \
    SIGNING_STORE_PASSWORD=... SIGNING_KEY_PASSWORD=... ./gradlew assembleRelease

Releases must be signed with the same key (certificate SHA-256
`34:BD:F6:84:A7:34:A2:6F:9A:61:FD:63:6D:77:4B:F1:84:EA:BE:E1:A7:D2:2C:30:71:65:94:ED:3C:57:F3:DC`),
otherwise Android refuses to install them over the existing app.

Design notes: [docs/design.md](docs/design.md).
