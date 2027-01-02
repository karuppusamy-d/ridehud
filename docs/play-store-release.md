# Publish to Google Play

How to build signed bundles of the phone and watch apps and upload them to Google Play Console. [The release process](release-process.md) covers versions, tags and release notes.

**Status (2026-12-30):** the phone and watch apps are in internal testing as `0.1.1-rc.1` (codes 101010 and 101011), built locally against staging without a git tag. Email and Google sign-in and a map download work in the phone app from Play. The watch app from Play has not been tried on a ride yet.

## 1. Create the app

| Field | Value |
|---|---|
| App name | `RideHud`, as in the app. It can be changed later |
| Package name | `net.techbuz.ridehud`. It is permanent and must match `applicationId` in both apps |
| App or game | App |
| Free or paid | Free. Pro is sold inside the app ([Play Billing](play-billing.md)), and a published free app can never become paid |
| Automatic protection | On. Google asks for extra testing when native code calls back into Java, as the map and routing libraries do, so ride with a build installed from Play. It can be turned off for a single release |

## 2. Create the upload key, once

Google keeps the key that signs what riders install (Play App Signing). The upload key only proves that an upload comes from us. Keep it outside the repository and back it up with its password.

```bash
mkdir -p ~/keys
keytool -genkeypair -v -keystore ~/keys/ridehud-upload.jks -storetype PKCS12 -alias upload -keyalg RSA -keysize 4096 -validity 10000
```

Add it to the git-ignored `local.properties`, with the full path:

```properties
RIDEHUD_UPLOAD_STORE_FILE=/full/path/to/ridehud-upload.jks
RIDEHUD_UPLOAD_STORE_PASSWORD=<password>
RIDEHUD_UPLOAD_KEY_ALIAS=upload
```

The same names work as Gradle properties. With none of them set, release builds are unsigned; with only some set, the build stops. The key signs the `play` phone build and the watch build, never `foss`.

## 3. Build the bundles

```bash
./gradlew :app:bundlePlayRelease :wear:bundleRelease
```

- Phone: `app/build/outputs/bundle/playRelease/app-play-release.aab`
- Watch: `wear/build/outputs/bundle/release/wear-release.aab`

The backend URL and the `RIDEHUD_FIREBASE_*` values from `local.properties` are fixed in the bundle. Staging values are right for internal testing. Never promote such a bundle to production: build a new one with every production value and a new version.

### Build them on GitHub

The [Play release](../.github/workflows/play-release.yml) workflow builds both bundles from a release tag without your `local.properties`, signs them and uploads them to a testing track.

1. Once, save the build values as the repository variable `PLAY_STAGING_PROPERTIES`, one `NAME=value` per line. All ten names must be there. They are the same as in `local.properties`. Nothing in it is secret, because every value ships inside the app:

   ```properties
   RIDEHUD_BACKEND_PROXY_URL=https://<staging address>
   RIDEHUD_FIREBASE_PROJECT_ID=<staging project ID>
   RIDEHUD_FIREBASE_APP_ID=<staging app ID>
   RIDEHUD_FIREBASE_WEB_API_KEY=<staging web API key>
   RIDEHUD_FIREBASE_GOOGLE_WEB_CLIENT_ID=<production web client ID>
   RIDEHUD_FIREBASE_AUTH_DOMAIN=<staging sign-in domain>
   PLAY_PRO_SUBSCRIPTION_IDS=<subscription ID>
   PLAY_PRO_LIFETIME_IDS=
   RIDEHUD_GROUP_RIDES_ENABLED=<true or false>
   RIDEHUD_GROUP_POSITIONS_ENABLED=<true or false>
   ```

   ```bash
   gh variable set PLAY_STAGING_PROPERTIES < play-staging.properties
   ```

   A final also needs `PLAY_PRODUCTION_PROPERTIES`, with the production values.
2. Once, set up the Environment `play-testing` as in [the plan](play-release-automation.md#environment-play-testing).
3. [Cut a candidate](release-process.md#cutting-a-release-candidate), then start a dry run with its tag. For a final, use `--ref main` and `-f track=closed`:

   ```bash
   gh workflow run play-release.yml --ref development -f tag=v0.2.0-rc.1 -f track=internal
   ```

4. Read the summary of the run: version codes, backend, whether group rides and live positions are on, the tracks on Google Play and the release notes. A dry run signs and uploads both bundles and lets Google check them, then discards everything.
5. Release it to the testers:

   ```bash
   gh workflow run play-release.yml --ref development -f tag=v0.2.0-rc.1 -f track=internal -f dry_run=false
   ```

   Phone and watch go live together or not at all. With `-f release_status=draft` both wait as drafts. Release them by running the workflow again with `-f release_status=completed`, which releases both in one step; in Play Console each app would have to be released separately.

The first dry run has no `PLAY_TRACKS` yet. It uploads nothing and prints the names of the tracks. Save them, the phone track first, and leave out the line for `closed` until both closed tracks exist:

```bash
printf 'internal=internal wear:internal\nclosed=<name> wear:<name>\n' | gh variable set PLAY_TRACKS -e play-testing
```

Running it again is safe. A version that is already on the track is left alone, and one that is on another track moves without a second upload, for example from internal to closed testing. Do not change anything in Play Console during a run, because that cancels the upload.

The workflow stops when:

- the tag was not made by the release flow, or a build value is missing or belongs to the other backend (`tools/release/play.py`);
- the phone bundle lacks the offline routing library;
- a bundle is signed with another key than `UPLOAD_CERT_SHA256` (`tools/release/sign-bundles.sh`);
- `PLAY_TRACKS` names a production or open testing track, or an internal track for `closed`;
- this version was halted in Play Console;
- the track already has a newer version, Google Play has only one of the two apps, or another track is in review (`tools/release/play_upload.py`).

It never releases to production. To upload by hand instead, download the unsigned bundles, which stay for 7 days, and sign both:

```bash
gh run download <run id> --name bundles
jarsigner -keystore ~/keys/ridehud-upload.jks -signedjar <signed>.aab <unsigned>.aab upload
```

Play accepts each `versionCode` only once, so every upload after the first needs a new version, normally a [release candidate](release-process.md#cutting-a-release-candidate).

## 4. Upload to internal testing

1. In **Test and release > Testing > Internal testing**, add testers by email, create a release, and upload the phone bundle.
2. Add the **Wear OS** form factor, then upload the watch bundle to its own Wear OS track. Phone and watch share the package name and the Play signing key, which they need to talk to each other.
3. Open **Protected with Play > Manage Play app signing** and copy the SHA-256 of all three signing keys, not the upload key, into App Check of the staging Firebase project. They are the classical and post-quantum halves of the current key, for Android 17 and later, and the key under **Previous app signing keys**, which older Android versions most likely use. [Google asks for all three](https://support.google.com/googleplay/android-developer/answer/9842756). Then link that project in Play Console's Play Integrity API settings. Without this the backend refuses the build. Play allows [five linked projects](https://developer.android.com/google/play/integrity/setup), so production gets its own link later.
4. Add the SHA-1 of all three keys to the production Firebase project, never to staging: Google allows [one project per package name and SHA-1](https://support.google.com/firebase/answer/6401008). To use Google sign-in in a staging build from Play, allow the production web client ID in the staging project under **Authentication > Sign-in method > Google**, and build the phone bundle with `-PRIDEHUD_FIREBASE_GOOGLE_WEB_CLIENT_ID=<production web client ID>`. Leave `local.properties` alone, because builds over USB need the staging ID. Email sign-in works without this.
5. Install both from the tester link and test a ride, sign-in, a map download and the watch.

## 5. Closed testing

Google asks for it before production: [at least 12 testers, opted in for 14 days in a row](https://support.google.com/googleplay/android-developer/answer/14151465). The days count per tester from the opt-in, so new candidates can go out during the test. A tester who leaves and comes back starts again at zero. Internal testing does not count, and Google does not say whether a tester with only the watch track does, so let every tester join on the phone.

Before the first release:

1. Decide on live positions. The closed test has them on, decided on 2027-01-03, while the checks by a lawyer and others in [todo/progress.md](../todo/progress.md) are still open. To turn them off, set `RIDEHUD_GROUP_POSITIONS_ENABLED=false` in `PLAY_STAGING_PROPERTIES` and [cut a new candidate](release-process.md#cutting-a-release-candidate), because the switch is built into the app.
2. In Play Console under **App content**, finish every declaration, with the [privacy policy](privacy-policy.md), the Data safety form and the [sign-in details](#the-account-for-googles-reviewers).
3. For the phone, open **Test and release > Testing > Closed testing** and use the track that is already there. Its name in the API is `alpha`. [Extra tracks cannot limit the countries](https://support.google.com/googleplay/android-developer/answer/9845334).
4. For the watch, choose the Wear OS form factor on the same page and create a closed track. Its name in the API is `wear:Closed testing - Alpha`.
5. In both tracks, set the countries where Play Console offers them, add the testers by email list or Google Group, and give an address for feedback.

Then release:

1. Save the names of all four tracks, because setting the variable replaces it. A name may contain spaces:

   ```bash
   printf 'internal=internal wear:internal\nclosed=alpha wear:Closed testing - Alpha\n' | gh variable set PLAY_TRACKS -e play-testing
   ```

2. Start [Play release](#build-them-on-github) as a dry run with `-f track=closed`, which lets Google check both apps. Then run it with `-f dry_run=false`. It replaces a draft release that was started by hand on these tracks.
3. Send the testers the opt-in link from the **Testers** tab. It appears only after Google has published the release. Everybody must open it and join.

Keep notes during the test. The [application for production](https://support.google.com/googleplay/android-developer/answer/14151465) asks how testers were found, what they used, what they said and what was changed because of it.

## 6. Before a public release

The open tasks are in [todo/progress.md](../todo/progress.md) under "Google Play release". Google's rules behind them:

- [Closed testing](#5-closed-testing): a personal developer account created after 13 November 2023 needs at least 12 testers, opted in for 14 days in a row, before it can apply for production.
- [Account deletion](https://support.google.com/googleplay/android-developer/answer/13327111): an app that creates accounts must offer deletion inside the app and on a web page. Both are described in [account deletion](account-deletion.md).
- [Privacy policy](https://support.google.com/googleplay/android-developer/answer/10144311) and [Data safety](https://support.google.com/googleplay/android-developer/answer/10787469): needed from the closed test on. The address and the answers are in [privacy policy](privacy-policy.md).
- [Sign-in details](https://support.google.com/googleplay/android-developer/answer/15748846): Google must be able to open everything, also the paid features. See [below](#the-account-for-googles-reviewers).
- [Store images](https://support.google.com/googleplay/android-developer/answer/9866151): a 512 x 512 icon ([branding/google-play.png](../branding/google-play.png)), a 1024 x 500 feature graphic without transparency, at least two phone screenshots, and a square watch screenshot of at least 384 x 384 without a device frame.

### The account for Google's reviewers

Reviewers sign in with an account of ours, on a phone whose Google account has bought nothing, so a purchase of ours does not reach them.

1. Create a RideHud account with an email and password, not with Google, in the Firebase project of the build that is reviewed. Confirm the email. Staging and production each need their own.
2. Enter it in Play Console under **App content > Sign-in details**. Keep the password working, or Google may reject the app.
3. Save its **User UID** from **Firebase console > Authentication > Users**, then deploy the backend. The list takes at most two accounts:

   ```bash
   gh secret set REVIEW_ACCOUNTS -e staging
   ```

   Use `-e production` for the account of a final version.

4. Sign in with it on a phone whose Play account has not bought Pro, and check that Pro is on.
