# AdMob readiness — Squid Ink

**Status: the game itself is unchanged and displays no ads.** Squid Ink today is
a single-file **web game**; Google AdMob is a *mobile-only* SDK and cannot serve
anything in a browser. This folder is the prepared seam so that when you
package the game for the App Store / Google Play, ad integration is a wrapper
task with zero game-code surgery.

What lives here:

| File | Role |
|---|---|
| `admob.config.example.json` | All Google **official demo test** unit IDs (verified 14.11.2026 from developers.google.com) + `REPLACE_ME` slots for your production IDs, placement + privacy policy |
| `AdsBridge.js` | No-op-in-browser seam: `screenChanged('ready'|'flying'|'dead'|'paused')` decides banner visibility; native hooks marked |
| `ADMOB-README.md` | This playbook |

---

## 1. Prerequisite: mobile packaging (NOT yet done — deliberate)

The repo currently ships only `index.html`. To reach the stores you need a
wrapper; the recommended path for a single-file canvas game is **Capacitor**
(official Ionic project, actively maintained):

```bash
npm init -y
npm install @capacitor/core @capacitor/cli @capacitor/browser
npm install @capacitor-community/admob      # v8.2.0 — actively maintained, MIT, bundles Google Mobile Ads SDK
npx cap init "Squid Ink" ch.example.squidink --web-dir .
npx cap add ios && npx cap add android
npx cap sync
```

Requirements to know before you start: **Android Studio + JDK 17** (Play),
**Xcode 15+ on macOS** (App Store — you cannot build iOS on this WSL box),
Capacitor ≥ 8.5 → min **iOS 15 / Android API 24**. The plugin pins Mobile Ads
SDK **25.4.x Android / 13.11.0 iOS** — leave the pins alone.

A WebView-in-a-native-shell is acceptable to both stores for casual HTML5
games, but the *proper* AdMob host is the native shell around the WebView —
that's exactly what `AdsBridge.js` assumes.

## 2. Platform configuration (exact, from Google + plugin docs)

**Android** — `android/app/src/main/AndroidManifest.xml`, inside `<application>`:

```xml
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-3940256099942544~3347511713"/> <!-- Android TEST app id (Google quick-start); swap for yours. NOT ~145800 — GMA 25.x rejects the 6-digit suffix and kills the app before launch -->
```

**iOS** — `ios/App/App/Info.plist`:

```xml
<key>GADApplicationIdentifier</key>
<string>ca-app-pub-3940256099942544~1458002511</string> <!-- iOS TEST app id (from Google's iOS guide); swap -->
```

plus the **SKAdNetworkItems** list — copy the current block verbatim from
Google's iOS Getting-Started guide (it rotates; don't transcribe it from
memory). Also set the plugin's banner ad-slot to `ADAPTIVE_BANNER` and
declare `NSUserTrackingUsageDescription` **only if** you go personalized/ATT
(see §4 — default plan says you don't).

Never commit `admob.config.json` with production IDs — it's gitignored;
IDs in config + manifest must be the **same app ID**.

## 3. Ad format & placement policy (the conservative choice)

**One anchored adaptive banner, bottom edge, visible only on the START and
GAME-OVER screens.** Hidden while `flying` and while `paused`. No
interstitials, no rewarded "continue?", no app-open ads.

Why (binding reasons, not taste):
- The flap control is **tap-anywhere on the canvas**; a banner during play
  sits in the play area → AdMob **mis-click/placement policy violation** and
  accidental-click revenue clawbacks.
- This game's published design law is "no streaks, no timers, no pressure".
  A rewarded revive would directly contradict the README's own ethics
  section. If you ever add ads that *offer* something, rewrite that section
  first — store reviewers compare the two.
- Bottom-anchored-on-overlay still avoids the top-right music/pause buttons
  (they occupy `top: 12px`) and the centrally placed "Dive / Dive again"
  buttons; keep **≥ 48 dp** clearance from any touch target, AdMob's own
  guidance.

Wiring sketch inside the wrapper's `MainActivity`/WebView host (already
mirrored by `AdsBridge.screenChanged`):

```ts
import { AdMob, BannerAdPosition, BannerAdSize } from '@capacitor-community/admob';

async function showBanner(cfg: any) {
  const id = Capacitor.getPlatform() === 'ios'
    ? cfg.ios.adUnitIds.banner || cfg.ios.demoAdUnitIds.anchoredAdaptiveBanner
    : cfg.android.adUnitIds.banner || cfg.android.demoAdUnitIds.anchoredAdaptiveBanner;
  await AdMob.showBanner({ adId: id, adSize: BannerAdSize.ADAPTIVE_BANNER,
                           position: BannerAdPosition.BOTTOM_CENTER, margin: 0,
                           isTesting: cfg.mode === 'development' });
}
// hide: AdMob.hideBanner(); destroy on leave: AdMob.removeBanner();
```

## 4. Privacy & consent (audience is Switzerland/EU — this matters)

Recommended default (already encoded in the example config):

1. **UMP consent gate** (Google's User Messaging Platform — the plugin exposes
   `AdMob.requestTrackingAuthorization`/UMP helpers; Play **requires** Google
   certified consent prompts for EEA users since 2024). One first-launch
   consent form → store the result → offer a "Your privacy choices" entry in
   the pause/settings screen so the form is re-openable (Play requirement).
   Create the message in AdMob UI → *Tools → Consent messaging* and put the
   generated **privacy-options URL** into `privacy.umpPrivacyOptionsUrl`.
2. **Non-personalized ads ON** (`personalizedAds: false`) → in EEA/UK/CH you
   may serve without granular consent, dramatically simpler.
3. **ATT (iOS App Tracking Transparency): DO NOT REQUEST** — this app tracks
   nothing, and non-personalized AdMob doesn't need IDFA. Only revisit if you
   consciously switch to personalized ads; then add the plugin's ATT helper +
   `NSUserTrackingUsageDescription` + App Store privacy-label changes.
4. `tagForChildDirectedTreatment: false` — the game isn't "directed to
   children" (general audience). ⚠️ If you *target* under-13s in Play's
   Teacher-Approved/Family route, AdMob policies change completely (COPPA,
   ads limited to non-personalized + no interstitials) — decide audience
   before store listing.

## 5. What YOU must do in the consoles (nothing I can pre-do)

**AdMob console** (admob.google.com):
1. Create app "Squid Ink" ×2 (Android package id, iOS bundle id).
2. Create **one BANNER ad unit per app** → paste the two unit IDs into
   `admob.config.json` (android/ios → `adUnitIds.banner`), copy app IDs into
   the two IDs' manifest/Info.plist slots.
3. *Settings → Test devices*: add your phone/device IDs (the console prints
   them in the logcat/Xcode console the first time a build with
   `isTesting:true` runs — or use "Add test device" from the banner SDK dialog).
4. Before release: flip config `mode: "production"`, set `isTesting: false`.
   Publishing with test units or clicking own live ads = invalid-activity ban.

**Google Play Console**: Data-safety form must declare Google Mobile Ads SDK
data collection (device identifiers/ad-serving data — Google publishes the
exact declaration template; copy it, don't wing it), Ads declaration =
"Display ads", app-ads.txt if you also host the web version (AdSense only —
not required for AdMob-in-app).

**App Store Connect**: App Privacy questionnaire mirroring the Mobile Ads
SDK disclosure (same data types), Privacy Policy URL required, Export
compliance: the Ads SDK uses no restricted encryption ("Uses Standard
Encryption" question = Yes for Google Mobile Ads per Google's docs).

## 6. Testing checklist (order matters)

1. Wrapper builds → run with **demo IDs + `initializeForTesting`**: a "Test
   mode" banner must appear on start screen, vanish on Dive, reappear on death.
2. Verify `AdsBridge.state()` → `{screen:'flying', bannerVisible:false}`.
3. Rotate + safe-area (notched iPhone): banner never covers pause/music.
4. Swap in **your production IDs with your device registered as test device**
   → real-looking ads, no revenue risk.
5. Fresh install → UMP consent form appears before first ad request.
6. Airplane-startup: game must remain fully playable without ad network.
7. Play Console pre-launch + App Store review screenshots: no ad visible
   during gameplay (they will check).

## 7. Honesty ledger (what is NOT true yet)

- ❌ No iOS/Android project exists in this repo — only the seam + playbook.
- ❌ Nothing here was built against Gradle/Xcode (neither toolchain is on
  this machine; no store policy was verified end-to-end for this app — §5
  lists the exact steps you must complete).
- ❌ `AdsBridge.js` is unexercised beyond syntax check: its native hooks are
  deliberately comments until a wrapper exists.
- ✅ Demo unit IDs and SDK version pins were copied from Google's and the
  plugin's official docs on 14.11.2026.
- ✅ `index.html`, game behaviour, and the web build are byte-identical
  (git diff proves it).
