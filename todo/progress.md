# Progress and Pending Tasks

Track deferred, follow-up, or pending tasks here (Rule 12 in `.agents/rules/agent-instructions.md`).

## Open

### Group rides
See `docs/group-rides-plan.md` and `docs/design/group-rides-prototype.html`.
- [ ] Phase 0 road test: screen off, through a real dead zone. The owner rode with the app on staging on 2 January 2027: it works, but one position every 10 seconds felt slow, so phones now send every 2 seconds. Measure the battery use and the data with that (`docs/group-rides-positions.md`).
- [ ] The invite page is online with a test fingerprint. Before invite links ship deploy it from `production` with only the Play signing fingerprint in `APP_CERT_SHA256` (`docs/group-rides-invite-page.md`).
- [ ] Have a lawyer check age, consent and location law before live positions are released.
- [ ] Ask Stadia in writing whether a route from its service may be shared with other riders in a group.
- [ ] Run `GroupRideKeystoreTest` on an old phone, best with Android 7 (API 25) and Android 11. It passes on an Android 37.1 emulator. The rule that tells a busy Keystore from a lost key was read only in the Android 17 source (`app/src/main/java/net/techbuz/ridehud/data/group/GroupRideStore.kt`).
- [ ] Have the encryption reviewed from outside before live positions are released, with the open question about a counter inside shared items (`docs/group-rides-encryption.md`, "Known limits").
- [ ] Let the live connection name the member number too. An old phone that gets a signal again after the same account moved to another phone closes the connection there once, and the rider has to tap to connect again (`docs/group-rides-connection.md`, "Known limits").
- [ ] Decide whether a phone that left a ride without a signal should also tell the server while the app is closed, for example with WorkManager. It is sent only while the app's process runs, and until then the group still sees the rider (`app/src/main/java/net/techbuz/ridehud/data/group/GroupRideRepository.kt`).
- [ ] Try the connection of a group ride on real phones: a real sign-in, network changes, the app hidden, a phone that sleeps for hours, and storage in the real Keystore (`docs/group-rides-connection.md`).
- [ ] Try the group ride screens on real phones before the switch goes on: the map in "See the route", a camera that reads the QR code from a screen, an invite link from a chat app, TalkBack, and the halt rule (5 seconds at 2 km/h or less, accuracy of 100 m) at traffic lights, on a climb and in a tunnel. These limits were only tested with made-up readings (`app/src/main/java/net/techbuz/ridehud/ui/group/RiderHalt.kt`, `docs/group-rides-screens.md`).
- [ ] Try the meeting point page on a real phone with real offline maps: the suggestions in a city and in a village, a tap on a small name, TalkBack, and a download from the page (`app/src/main/java/net/techbuz/ridehud/ui/group/MeetingPointPage.kt`).
- [ ] Add `shop=tea` to the food places of the region packs with the next map build. OpenStreetMap has 119 of them in Tamil Nadu beside 611 named cafes (counted on 31 December 2026), and none can be suggested or found today (`tools/region-builder/config/place-categories.json`).
- [ ] Have native speakers read the group ride texts in the 9 languages besides English (`app/src/main/res/values-*/strings_group.xml`).
- [ ] Say on the watch that End ride also leaves the group. It needs a new field in the protocol between phone and watch. The lock screen says it, and the notification while the rider shares their position (`docs/group-rides-positions.md`, "Known limits").
- [ ] Road test of live positions with two phones on staging before they are released: sending with the screen off, battery use, a dead zone, the look of the notification as a Live Update, TalkBack, and Android 7 to 15 (`docs/group-rides-positions.md`).
- [ ] See the other riders on a real watch during a ride: whether the initials can be read in sunlight, how smoothly they move, and battery use against a ride without a group (`docs/group-rides-positions.md`, "On the watch").
- [ ] Keep a disc at the edge of the watch radar from jumping between two free places when its rider is at a bearing in the middle, about 30 degrees ahead or 137 behind: stay on the same side until the other one is clearly nearer (`core/hud/src/main/java/net/techbuz/ridehud/core/hud/RadarRiders.kt`, `atEdge`).
- [ ] Look at the pins of the riders on a real phone during that road test: several riders who move, online and offline maps, a rider's own map style, a change of theme, riders at the same place, and TalkBack on the rider list (`app/src/main/java/net/techbuz/ridehud/map/RiderPins.kt`).
- [ ] Test on a device that `MapStyleRuntime` keeps the route above the pins faint and in its place, also over a rider's own map style. The map library is native, so no JVM test reaches it; it was seen in an emulator, last on 2 January 2027 with all looks of the riders (`app/src/main/java/net/techbuz/ridehud/map/MapStyleRuntime.kt`).
- [ ] Before a build with `RIDEHUD_GROUP_POSITIONS_ENABLED` goes to the closed test or further: the lawyer and native speakers for the consent (`group_live_consent_*` in `app/src/main/res/values-*/strings_group.xml`). The privacy policy covers live positions since 2026-12-31, but no lawyer has read it. Ask the lawyer also whether pressing the button under the line "you agree to share your live position" is enough as consent. `0.2.0-rc.1` has them on for internal testing.
- [ ] Have a lawyer read the terms of use (`web/terms/index.html`) together with the privacy policy.
- [ ] Give support a way to act on a report. The email names the ride and the number of the rider, but nothing finds the account behind them, and the server deletes the ride when it ends. Decide how long that may be kept and who may look (`backend/worker/src/ride-room.ts`, `accountOf`).
- [ ] Decide whether the rider list should tell a rider who does not share their position from one whose first position has not come. Both read "No position received yet" (`app/src/main/java/net/techbuz/ridehud/ui/group/RiderPlaces.kt`).
- [ ] Decide on the road test whether "All together" needs a second, larger distance to end it. It can come and go while a rider is about 500 m behind the next one (`app/src/main/java/net/techbuz/ridehud/domain/group/GroupRideRules.kt`).
- [ ] Show a rider who comes back to the shared line more than 50 m after a regroup stop they skipped as on the line. Until the directions give that stop up, the others see a straight distance and no order (`app/src/main/java/net/techbuz/ridehud/navigation/GroupWay.kt`, `spot`).
- [ ] Plan and pack a shared route on a real phone with real offline maps, and measure there how long the largest package takes to open and to start. It was only measured on a computer (`app/src/main/java/net/techbuz/ridehud/data/group/RoutePackage.kt`).
- [ ] Name a place without a map also when the straight line has a gap of 5 km or more, for example a town across a bay. Joining `LineMapGaps.atPlaces` with `along` needs a shortest length for each gap, or edges of maps would offer regions that are not needed (`app/src/main/java/net/techbuz/ridehud/data/group/SharedRoutePlanner.kt`).
- [ ] Limit how many points of a shared route may lie in one spot. A package made on purpose with 50,000 equal points still makes `RouteTracker` search the whole line for each turn, about 0.3 seconds on a computer when the ride starts and longer on a phone (`app/src/main/java/net/techbuz/ridehud/data/group/RoutePackage.kt`).
- [ ] Try regroup stops on real phones and roads, with a real server: the way back to the shared route on a weak signal, out-and-back roads and round trips, a restart on the way, Pick on the map, and TalkBack (`docs/group-rides-regroup.md`).
- [ ] Show the regroup stop in the notification and on the watch, which say nothing of it yet. The dim view shows a close one, and the locked view shows no group line on purpose (`docs/group-rides-plan.md`, "On the phone").
- [ ] Decide whether the leader should be offered more kinds of places along the route than fuel, toilets and drinking water (`app/src/main/java/net/techbuz/ridehud/ui/group/RegroupScreens.kt`).
- [ ] Publish the refusal of an older stored command before it counts as settled. A third command that arrives between the two steps can clear it before the leader has seen it (`GroupRideRepository.whyNotLeading`).

### Ride notifications, lock screen and shared places
See `docs/ride-notifications-and-shared-places.md`.
- [ ] Test on real phones: the lock screen ride view on Samsung, Xiaomi, OPPO, vivo and OnePlus (some need an extra "show on lock screen" permission), Live Updates in Samsung's Now Bar, and battery use with the screen kept on.
- [ ] On a real phone, check that the locked ride view stays on in a handlebar mount with Keep Screen On, and goes dark in a pocket (`app/src/main/java/net/techbuz/ridehud/ui/ride/PocketSensor.kt`). A rider confirmed the fix on a Galaxy S25; a mount, rain on the sensor and other phones are still open.
- [ ] Ask Samsung to approve RideHud for the Now Bar. One UI shows other apps' Live Updates there only if they are on Samsung's list or the phone's developer option "Live notifications for all apps" is on (reported in https://github.com/nightscout/AndroidAPS/issues/5407). Do not use the hidden `android.ongoingActivityNoti.automation` extra: it skips that list and is reported to label the ride "Gemini Intelligence".
- [ ] Share a location from Telegram, Signal and Google Messages on a real phone and compare it with `SharedLocationParserTest`. WhatsApp is confirmed.
- [ ] With a paired Wear OS 7 watch, check that the phone's ride notification does not appear next to the watch app's own (`wear/src/main/java/net/techbuz/ridehud/sidecar/RideNotificationBridging.kt`).
- [ ] Decide whether to open Google Maps short links after asking the rider. Google's terms leave it unclear, so it is not built.
- [ ] Test Unlock on the locked ride view on Android 7 (API 25) with a PIN set; it uses other window flags there and has only been unit tested. Check there too that open dialogs and sheets are covered when the phone locks: Android 9 and older use a private window list (`app/src/main/java/net/techbuz/ridehud/ui/ride/RideLockScreenController.kt`).
- [ ] Follow a GPX track exactly. RideHud only plans its own route to the end of one (`data/gpx/GpxTrip.kt`).
- [ ] Remember which stops were visited when a ride is resumed after Android closed RideHud. The saved route keeps all its stops, so a reroute right after resuming away from the line can go back to one already visited (`navigation/NavigationService.kt`, `data/navigation/ActiveRouteStore.kt`).
- [ ] Check the new map controls on a real phone: tapping small names with gloves, the ride buttons in sunlight, TalkBack with speech, sending a trip to WhatsApp, and Skip next stop and Go here instead during a ride. So far they ran only on a Pixel 10 emulator, without a Pro account or online routing.
- [ ] Open the Save or Share window when the phone was turned while its online result was still looked up. The answer goes to the old screen, so nothing opens (`ui/explore/ExploreScreen.kt`, `withLocated`).
- [ ] Keep the whole destination name when a trip shared from RideHud has only unnamed stops and the name itself contains " via ". It is cut there, but the position is right (`data/share/TripShare.kt`, `destinationIn`).
- [ ] Keep the ride until the new route is found when a map link pasted into search replaces it, as Go here instead does. Without a signal the rider is left with no route (`ui/RideHudAppViewModel.kt`, `openSearchResult`).
- [ ] Test that a map tap keeps a pending stop through `RideHudAppViewModel.closePlace`, and that the Route options badge follows `avoidSummary`. Only the logic below them has tests.
- [ ] Let a rider call off a slow stop lookup in the stop editor and keep their other changes. Until it ends, only Discard gets them out (`ui/explore/StopEditor.kt`).
- [ ] Offer Undo when Back or the cross closes a route with stops. The whole trip is dropped at once (`RideHudAppViewModel.leaveDirections`).

### Multilingual support (Wave 1 + Wave 2 + Tamil and Hindi)
See `docs/internationalization.md`.
- [ ] Verify per-app language switching on real hardware: Android 13+ System Settings App Language sync, API 25-32 phone `MainActivity` recreation and live `NavigationService` channel/notification refresh, scrollable 11-entry language picker, and Wear OS 3 vs Wear OS 4+ watch language sync over `/ridehud/v1/settings`.
- [ ] Field-test non-English `TextToSpeech` voice guidance across all 9 translated locales (including missing voice pack fallback to English) over a helmet Bluetooth intercom.
- [ ] Verify offline and online map label rendering on real hardware: Devanagari (`hi`) and Tamil (`ta`) HarfBuzz shaping via bundled `font-faces` TTFs, and Japanese/Korean (`ja`, `ko`) labels via Android system `localIdeographFontFamily("sans-serif")`.
- [ ] Look at the translated layouts on a real phone and round watch, in sunlight and with gloves.

### Combined offline maps and download prompt
- [ ] With a staging account and a `play` build (`docs/test-against-staging.md`), download two neighbouring region packs from the map prompt. Check the join along the real clipped border, the progress card, the start after sign-in, and the free limit card. So far these ran only on rectangular test extracts and in unit tests.
- [ ] Offline routes that cross a region border use the basic `PmtilesRoutingProvider`, without Curvy or Scenic. Decide whether to build overlapping or merged Valhalla tiles in `tools/region-builder/`.
- [ ] Put search scores from different regions on one scale. The text part is relative to the best hit in each region's own database, so a weak match far away can outrank a better one nearby (`InstalledPlacesSearch.kt`, `PlaceRanking.kt`, and the same formula in `tools/region-builder/ridehud_region_builder/places.py`).
- [ ] Refuse redirects of OpenFreeMap tile requests to another host. The tile list's address is checked, but `mapHttpClient` follows redirects, so OpenFreeMap could pass tile positions on. It sends none today, and custom map sources may need theirs (`OpenFreeMapTiles.kt`, `AppContainer.kt`).
- [ ] Show those highways with no signal too: add trunk roads at zoom 5 in `tools/region-builder/ridehud_region_builder/maptiles.py`, then rebuild and publish every pack.

### Routes on a weak signal
See `docs/offline-routing-and-search.md`.
- [ ] Test on a real phone with a weak signal, also without downloaded maps: a ping answer that takes more than 10 s would cut off a slow online route (`data/navigation/StadiaValhallaRoutingProvider.kt`). Measure what the pings on an idle connection cost in battery.
- [ ] Keep a refreshed sign-in token when the native route wins while it is being fetched. The answer is dropped today and the next request asks again (`FirebaseProxySession`, `FirebaseAuthRestClient.refresh`).
- [ ] Do not lose an interrupt that arrives before the native call has started (`ridehud_valhalla_jni.cpp`). The abandoned route then runs to its end and the next offline route waits for it.

### Offline maps along the route

- [ ] Test the view model wiring of `mapPrompt` and `downloadRegions`: the order in which starting, running and finished downloads are read, the picks of the shown route, and the one coroutine for several regions. Only the functions they call are tested (`app/src/main/java/net/techbuz/ridehud/ui/RideHudAppViewModel.kt`).
- [ ] Stop counting the space of a region that is unpacking twice. `outstandingBytes` still includes what is already written, so another download can be refused although it fits (`app/src/main/java/net/techbuz/ridehud/data/map/OfflineRegionStore.kt`, used in `data/map/download/RegionDownloadManager.kt`).
- [ ] Put real region outlines in the catalog instead of boxes. The boxes of neighbours overlap, so the rider often has to tick the right region (`app/src/main/java/net/techbuz/ridehud/data/map/catalog/RegionCatalogClient.kt`, `data/map/LineMapGaps.kt`).
- [ ] Leave scattered packs such as Puducherry out of the prompt for the rider's own position, which still lists them by their box (`app/src/main/java/net/techbuz/ridehud/data/map/download/MapDownloadPrompt.kt`).
- [ ] Have a native speaker check the new `map_prompt_route_*` texts (`app/src/main/res/values-*/strings_explore_ride.xml`).

### Trip templates and rider tools

- [ ] Check the Nearby buttons for water, bike repair and motorcycle workshops with a downloaded region pack; an imported `.pmtiles` file has no place list (`data/navigation/NearbyPlaces.kt`).
- [ ] Try "Test helmet audio" with a real Bluetooth helmet headset, and on a phone without a speech engine (`navigation/HelmetAudioTest.kt`).
- [ ] Decide whether the riding lock should also cover deleting places and lists on Saved > Places; it never did (`ui/saved/SavedScreen.kt`).
- [ ] Decide whether ride notes, tags, packing lists and templates should join cloud sync. They are only on the phone and in Android's own backup today (`docs/rider-tools.md`).

### M0 - Feasibility Spike
- [ ] Run on-device paired phone + Wear OS hardware validation for Gates G2, G4, G5, and G6 (airplane-mode `.pmtiles` render, locked-phone FGS progression, real watch ambient/haptics, and Bluetooth disconnect/reconnect recovery). See `docs/m0-feasibility-spike.md`.

### M1 - Riding Prototype
- [ ] Run real paired phone + Wear OS field validation for Gates G7, G8, G9, and G10 (physical ambient haptics, 30-60 minute power drain, airplane-mode off-route ride, and force-stop/permission recovery on physical devices). See `docs/m1-riding-prototype.md`.

### M2 - Closed-Beta MVP
- [ ] Benchmark HUD map style on a mid-range physical phone (frame time, cold start, memory) during closed-beta field rides.

### M3 - HUD Prototype Implementation
- [ ] Implement a real `CloudSyncBackend` (opt-in, end-to-end encrypted, no third-party analytics) behind `AccountRepository`. Firebase sign-in works independently of sync (`app/src/main/java/net/techbuz/ridehud/data/account/AccountRepository.kt`).
- [ ] Add a `TEST_HAPTIC` sidecar command for the prototype's Test Buzz button on the Watch Sidecar screen (`core/protocol`, `ui/settings/SettingsScreens.kt`).
- [ ] Validate on real hardware: Chase Radar 3D frame time and battery on a physical watch, corridor refresh on real rides, and `ridehud_watch_v1` capability replication on paired devices.
- [ ] Validate Wear OS 6 keep-awake and AOD fixes on hardware: active-ride `KEEP_SCREEN_ON`, idle and arrived screen sleep, AOD > 25 s with `POST_NOTIFICATIONS` granted vs denied plus Settings recovery, `onTimeout()` / background-start resume notification, and verifying `vis only` / `doLaunchHomeActivity` is cleared when granted (`wear/src/main/java/net/techbuz/ridehud/presentation/MainActivity.kt`, `WatchHudApp.kt`, `WatchNavigationService.kt`). Hardware run 2026-12-20 on the review build: active-ride keep-awake, toggle, idle/arrived sleep, AOD in and out with notifications granted, Bluetooth drop recovery (also in AOD) and arrival under Bluetooth flaps all passed; with notifications denied, AOD sends the watch to the watch face as expected. Still to check: Settings recovery after re-granting notifications, and the `onTimeout()` / background-start resume notification.
- [ ] Validate phone permission prompts and sleep-resilience fixes on hardware: startup + ride-start Location and `POST_NOTIFICATIONS` prompts, permanent-denial Settings fallback, and locked/sleeping phone continuous Sidecar sync without watch `DELAYED` / `Reconnecting...` (`app/src/main/java/net/techbuz/ridehud/ui/RideHudApp.kt`, `navigation/NavigationService.kt`, `navigation/NavigationWakeLock.kt`). Locked, pocketed phone for 5 min or more (device test C3) was not run on 2026-12-20.
- [ ] Test `Wake for turns` on the Galaxy Watch (SM-R870): that it lights up before a turn from always-on and with Always On Display off, how soon it rests again, how often the always-on distance updates, whether it is readable in daylight, and battery use against Always on over the same ride (`wear/src/main/java/net/techbuz/ridehud/presentation/WatchTurnWake.kt`, `docs/watch-ride-screen.md`). Then decide whether it should be the default.
- [ ] Compare the dim map's `Smooth`, `10 a second` and `Once a second` on the Galaxy S25: the real refresh rate (Developer options > Show refresh rate) and battery use over a 30-minute replay (`app/src/main/java/net/techbuz/ridehud/map/MapLibreHudView.kt`).
- [ ] Watch AOD/keep-awake review follow-ups: add an activity-level (Robolectric or instrumented) test that reads `window.attributes.flags` across resume, pause and ambient in `MainActivity` (current tests drive `WatchKeepScreenOnController` with fakes); add a runtime-level test that drives `WatchSidecarRuntime.onPhoneCapabilityUpdated` with a fake sender and clock (idle sends once with no trailing retries, active degraded keeps recovery retries; the current test checks only the routing predicates); add tests for `WearablePhoneSidecarTransport` wiring (capability listener cache update/invalidate, `submitNavMessage` task-to-`Result` mapping); during a 15 s mid-ride Bluetooth drop, log how long GMS holds a NAV `sendMessage` task, since `LatestNavTickDispatcher` sends nothing new for up to `NAV_TASK_ABANDON_TIMEOUT_MS` (15 s) after a 1.5 s timeout.
- [ ] Confirm on a real watch that the radar rider pointer no longer jumps back and forth (for example 1 -> 10 -> 7 -> 11 -> 8 -> 12; seen on 2026-12-20 during a phone Replay ride). It was never reproduced: `animateTo` did not draw backwards in unit tests or on the emulator, so the earlier guess about its suspending `snapTo` was wrong. `PoseAnimator` (`wear/src/main/java/net/techbuz/ridehud/presentation/PoseAnimator.kt`) now finishes an interrupted slide and keeps sliding when a new corridor arrives. If it still jumps, log the sequence number and position of each accepted tick on the watch.
- [ ] Deferred review follow-ups: optional distinct watch `"Waiting for GPS"` state instead of pre-fix `NAVIGATING` heartbeat (`app/src/main/java/net/techbuz/ridehud/navigation/NavigationSessionCoordinator.kt`), Android rationale edge case when location is revoked in system Settings or first prompt dismissed (`app/src/main/java/net/techbuz/ridehud/ui/AppPermissions.kt`), a coroutine test exercising `trailingFlushJob` scheduling and cancellation in `WatchNavigationService`, reconciling `watchFreeRoamMap` if asynchronous foreground promotion throws `SecurityException` inside `NavigationService.onStartCommand` (Round 3 `R3-1`, `app/src/main/java/net/techbuz/ridehud/navigation/NavigationService.kt`, `app/src/main/java/net/techbuz/ridehud/di/AppContainer.kt`), and a unit test exercising combined-field `SET_PREFS` rejection through `AppContainer.onWatchPrefsUpdated` (Round 3 `R2-3` note).

### Theme previews and switching

- [ ] Try the watch theme switcher on a real watch: swipe, crown, the wait for the phone's answer, and closing at 8 km/h (`wear/src/main/java/net/techbuz/ridehud/presentation/ThemeSwitcher.kt`, `docs/theme-previews.md`).
- [ ] Try the two-finger tilt on a real phone while the map follows a ride (`app/src/main/java/net/techbuz/ridehud/map/TwoFingerTilt.kt`).
- [ ] Add tests for sending a theme again during a ride (`app/src/main/java/net/techbuz/ridehud/navigation/NavigationService.kt`), and for the comparison in Theme Studio ending when a watch comes back (`app/src/main/java/net/techbuz/ridehud/ui/studio/StudioScreen.kt`). The second needs a Compose test on a device.
- [ ] Have the watch confirm the theme it shows. The phone now takes it from the watch being in range just after sending, so a watch that leaves at that moment can be shown with the wrong theme (`app/src/main/java/net/techbuz/ridehud/ui/WatchThemeMemory.kt`).
- [ ] Send the watch's screen shape to the phone, so previews are square for square watches (`app/src/main/java/net/techbuz/ridehud/ui/studio/ThemePictures.kt`).

### M3 - Offline Valhalla NDK (:offline-valhalla)
- [ ] Profile large-radius searches on dense regional packs in `SqlitePlaceSearch.kt` and first-open directory scans in `ridehud_valhalla_jni.cpp`. Compare directory startup with the preferred memory-mapped tar path.
- [ ] Consider versioned tile paths or an install generation counter so in-place replacement with identical size and mtime always forces `OfflineValhallaRouter` reload (`offline-valhalla/src/main/java/net/techbuz/ridehud/offline/valhalla/ValhallaConfig.kt`).

### Offline routing, search and rerouting
- [ ] Rebuild and publish the region packs so riders get the `restrictions` layer; packs already published do not have it (`docs/region-builder-pipeline.md`).
- [ ] Make turn costs depend on the driving side (cheaper left turns in India) so loops and left slips are preferred over crossing turns (`data/map/routing/OfflineRouter.kt`).
- [ ] Time a long offline trip (100-350 km) on a mid-range phone. Memory was measured on a Mac JVM (`docs/offline-routing-and-search.md`); the time on a phone was not.
- [ ] Prefer local street names over `ref` codes such as "SHU88" in instructions when a nearby segment carries a name.
- [ ] Show a distinct rerouting state on the watch; today it sees `OFF_ROUTE` until the new route revision arrives.
- [ ] Pass the rider's course when planning from Explore while moving, as rerouting already does (`ui/RideHudAppViewModel.kt`).
- [ ] Make bank short names find their branches and ATMs: "sbi atm" misses nearby ATMs because the map data names them "State Bank of India". Add short names (SBI, IOB, BOB and so on) as `alt_names` in the region builder (`tools/region-builder/ridehud_region_builder/places.py`).
- [ ] Show the speed limit beside the rider's speed on the phone and watch during a ride, with a gentle alert (colour change and one short watch vibration after a few seconds about 5 km/h over) that is easy to turn off. Show nothing where the limit is unknown, and never guess. The routing tiles already hold the limits: a Valhalla `/route` call with `format=osrm` and `shape_attributes.speed_limit` returns `maxspeed` per segment, tested only with the desktop engine (`offline-valhalla/`, `core/protocol/`). In Tamil Nadu, limits cover 71% of motorway, 37% of trunk, 9% of primary and 2% of all road length, so do not draw them on the map. Limits may be those for cars, and riding without a route needs `trace_attributes` in the JNI layer.
- [ ] Merge doubled station and bus station markers: about 20 railway stations and 100 bus stations in Tamil Nadu have a second marker within 200 m, often one OSM node and one area for the same place (`tools/region-builder/ridehud_region_builder/rider_overlay.py`).
- [ ] Find the right pass of a stop or turn on a road that is ridden twice. Without a turn between the passes, `RouteTracker.maneuverPositions` takes the first one: on a 4 km loop back to a cafe, the stop at 4,500 m is found at 500 m and ticked off there. The same happens to a stop that is in the trip twice in a row (`app/src/main/java/net/techbuz/ridehud/data/navigation/RouteTracker.kt`).

### v1 architecture
- [ ] Look again when a rider who already owns Lifetime buys a subscription and Play lists only the old purchase at first: the old one then counts as the answer, so Pro appears at the next resume, refresh or restore. Matters once Lifetime Offline is sold (`PlayEntitlementRepository.kt`, `reconcile`).
- [ ] Clear a failed restore message in an open plan dialog when a later check finds the purchase; today it stays beside the Pro plan until the dialog is closed (`UpgradeBilling.kt`, `render`).
- [ ] Validate Play resubscription after expiry with a license tester. Confirm whether Play supplies the obfuscated account ID and ensure a receipt without an owner stays Free and unacknowledged (`docs/play-billing.md`).
- [ ] Retry on-device Balanced when a downgrade lands during a native reroute; today that one reroute falls through to PMTiles and can fail without its coverage, and the next one recovers (`FallbackProviders.kt`).
- [ ] Finish the purchase tests on a phone: cancel, a slow test card, restore after a reinstall, and a second RideHud account. Buying Pro works in `0.2.0-rc.1` from Play (`docs/play-billing.md`, "Make a test purchase").
- [ ] Create the Lifetime Offline product in the Play Console, or hide that plan while no such product is configured: the plan dialog describes it without a button (`UpgradeDialog.kt`).
- [ ] Check the Explore preview and Studio dialog on small screens (`TripSummaryTest` passes on a Pixel 10 emulator), and compare Curvy and Scenic on installed regional routes, including PMTiles fallback (`ui/explore/ExploreScreen.kt`, `ValhallaRouteRequest.kt`).
- [ ] Profile startup staging reads in `RegionDownloadManager.kt` and the no-preference pack scan in `AppContainer.kt` with a large installed library. Check main-thread startup cost before moving restore off-thread.
- [ ] After staging approval, confirm anonymous denial and real R2 signing, repeat pause and resume across a publication on a phone, and verify offline JNI routing and search after restart (`docs/region-staging.md`).

### v1 open-core M5 - Backend Proxy
- [ ] Before rollout, check in a build from Play against staging: the sign-in after Android restarts the app, sign-out, token renewal and separate rider quotas. Email sign-in, map downloads and online search work in `0.2.0-rc.1` (`docs/firebase-setup.md`).
- [ ] Before production, test separate quotas for two installations of the same app and fresh live headers from `AppContainer.kt` with the M6 identity provider.
- [ ] Decide how a place lookup counts toward the Free allowance: a search, opening its result and an online route now use 3 of the 15 monthly requests, and a search that uses the last one returns results the rider cannot open (`backend/worker/src/quota.ts`).
- [ ] Finish the GitHub `production` Environment before launch. On 2027-01-03 it had none of `GOOGLE_SERVICE_ACCOUNT_EMAIL`, `GOOGLE_SERVICE_ACCOUNT_PRIVATE_KEY`, `PLAY_PRO_SUBSCRIPTION_IDS`, `APP_CERT_SHA256` and `RIDES_ENABLED`, which staging has (`docs/github-workflows-infra.md`).
- [ ] Run the phone steps in `docs/test-against-staging.md` and correct anything that differs; they are not tested yet.
- [ ] Before launch, check App Check in the production Firebase project, which is separate from staging: `PLAY_RECOGNIZED` required, the default device integrity setting, all three Play SHA-256 fingerprints and no debug one (`docs/test-against-staging.md`).
- [ ] Decide before the first public release whether production stays on `workers.dev` or moves to a custom domain (`WORKER_CUSTOM_DOMAIN` instead of `WORKERS_DEV_SUBDOMAIN`, `docs/github-workflows-infra.md`). `RIDEHUD_BACKEND_PROXY_URL` is built into each app release, so a later move must keep the old address working for installed versions.

### v1 open-core M2 - Region Builder Pipeline
- [ ] Install rclone in the CI `Region builder` job so the FakeR2 publish and promote tests run there instead of skipping; today they run only in the builder image (`.github/workflows/ci.yml`, `tests/test_r2_rclone.py`, `tests/test_promote.py`).
- [ ] Consider replacing Ubuntu's rclone 1.60.1 (late 2022) in the builder image with a pinned, checksummed upstream release, as `pmtiles` is; test it with `tests/test_r2_rclone.py` first (`tools/region-builder/Dockerfile`).
- [ ] Rerun `monthly-build.sh --provider gcp --regions in-telangana,in-puducherry` after an authorized remote R2 inventory confirms missing states, then replace the 35-60 minute estimate in `tools/region-builder/infra/gcp/README.md` and `tools/region-builder/infra/README.md` with the measured run. See `docs/region-staging-readiness.md` for environment separation (`ridehud-packs` vs. `ridehud-packs-staging`), inventory prerequisites, blockers, and cost drivers. Consider printing `df` in the driver summary. Hetzner (`--provider hetzner`) stays untested until there is an account.
- [ ] Rebuild and publish every staging pack once the offline shops, named places, house numbers and the new map markers (health, police, toilets, food, lodging, bank, ATM, stations and airports) are merged; packs built before that lack them. The last two runs, on 28 December 2026, built only Tamil Nadu and Puducherry (`.github/workflows/build-region-packs.yml`, `tools/region-builder/config/place-categories.json`).
- [ ] Add a reviewed way to promote staging packs to `ridehud-packs`, so production no longer needs the rented VM; `promote.py` refuses that bucket today (`tools/region-builder/ridehud_region_builder/promote.py`).
- [ ] R2 retention (the 9 GB check in `build-region-packs.yml` stops publishing after about eight monthly runs without it): nothing deletes old immutable builds under `packs/<region_id>/<build_id>/`. An age-based lifecycle rule could delete a region's current pack after a few failed months, so write a pruning step that keeps every build `latest.json` or `catalog.json` still references (`tools/region-builder/ridehud_region_builder/publish.py`).
- [ ] Decide whether the Toilets button and markers should skip `access=private` (about 11 of 691 in Tamil Nadu) (`tools/region-builder/config/place-categories.json`).
- [ ] Rider overlay skips POIs mapped only as multipolygon relations (tags on the relation, not on a node or closed way) (`tools/region-builder/ridehud_region_builder/rider_overlay.py`).

### Google Play release
See `docs/play-store-release.md`.
- [ ] Finish the automatic uploads (`docs/play-release-automation.md`). `0.2.0-rc.1` went to internal testing this way, and offline directions work on the phone. Check that the watch updates to it from Play and talks to the phone. Before closed testing, create a closed track for the watch and add the `closed` line to `PLAY_TRACKS`. After that phase 3, finals with the production values.
- [ ] Make Google sign-in work in staging builds from Play. It fails in `0.2.0-rc.1`, which has the web client ID of staging, while the Play SHA-1 fingerprints belong to the production project. The staging project already allows the production web client ID. Put that ID in `PLAY_STAGING_PROPERTIES`, and cut the next candidate (`docs/play-store-release.md`, "Upload to internal testing").
- [ ] Check that a phone with Android 17 and a watch with an older version still talk to each other when both are installed from Play, which signs for them with different keys.
- [ ] Put the SHA-256 of all three Play signing keys, separated by commas, in `APP_CERT_SHA256` of the `production` Environment before group ride invites open in the app from Play (`docs/group-rides-invite-page.md`).
- [ ] The backend with `POST /v1/account/delete` is on staging since 2026-12-30. Deploy it to production before the app that calls it, and try the deletion on staging with a password account and a Google account. Also send the token of a deleted account to `accounts:delete` once more: a second try counts as done only when Firebase answers `USER_NOT_FOUND`.
- [ ] Enter `https://ridehud.techbuz.net/privacy` in Play Console, and submit the Data safety form, which is saved as a draft (`docs/privacy-policy.md`).
- [ ] Check that Cloudflare no longer stores the addresses of requests, which staging should not do since 2026-12-31 (`observability` in `backend/worker/wrangler.staging.json`). Make one online search that works and one that fails, and look in Workers Logs that no entry shows their words or position.
- [ ] Before the closed test: check that the account for Google's reviewers has Pro on a phone whose Play account has not bought it. Before the public release: create the same account in the production Firebase project and set `REVIEW_ACCOUNTS` there (`docs/play-store-release.md`).
- [ ] Run the closed test Google requires before production: at least 12 testers, opted in for 14 days in a row. Internal testing does not count.
- [ ] Deploy the production backend and build the public release with the production backend URL and Firebase values, never by promoting a staging bundle. `api.ridehud.techbuz.net` did not resolve on 2026-12-29.
- [ ] Make the 1024 x 500 feature graphic and the phone and watch screenshots, and update the listing text to the RideHud name.

### Repository maintenance
- [ ] Before the first official Google Play release or merging the first major external contribution, audit historical pre-CLA commits, have Indian legal counsel check the final wording of `CLA.md` v1.0 (electronic acceptance, employer authorization, patent retaliation) and `TRADEMARK.md`, verify per-flavor dependency and provenance records, and prepare the binary distribution terms for the `play` release.
- [ ] After PR #4 merges and the first signature creates `cla-signatures`, add branch protection or a ruleset on `cla-signatures` blocking force-pushes and deletion and restricting updates to GitHub Actions.
- [ ] If external contribution volume grows, consider moving the CLA check to a dedicated GitHub App (independent `app_id` check boundary) and sharding signatures per GitHub account ID instead of one `cla.json`.
- [ ] Attach signed `foss` phone and watch APKs to GitHub Releases once a signing key is set up: build them in `.github/workflows/release.yml` and pass them to `tools/release/release.py` with `--asset`.
- [ ] Add `java-kotlin` back to CodeQL default setup once CodeQL supports Kotlin 2.5 (CodeQL 2.27.7 stops below 2.4.30, so its first run failed and default setup dropped the language): `gh api -X PATCH repos/karuppusamy-d/ridehud/code-scanning/default-setup`.
- [ ] Cut local release candidates in a temporary git worktree (`tools/release/release.py candidate`), so a run that fails before its commit cannot discard tracked edits made while it ran.
- [ ] Publish signed `foss` builds and evaluate alternatives to Play Services for F-Droid distribution (`app/build.gradle.kts`).
- [ ] Remove the `ws` override from `backend/worker/package.json` once `miniflare` itself depends on `ws` 8.23.4 or newer. As of 5.20261217.1 it pins 8.23.1, which has two denial-of-service advisories (GHSA-25qv-j4h4-x525, GHSA-w7p6-25gg-jppr).

### Deferred (v2+)
- [ ] Validate Battery Saver Ride View on a physical OLED phone (Galaxy S25): check dimmed brightness legibility at night vs sunlight pre-turn brightening, MapLibre wireframe restyle timing on 3D->2D transitions, lock-screen tap-to-wake / Unlock flow, and that the hidden status bar and navigation pill stay hidden after waking on One UI (`docs/battery-saver-ride-view.md`).
- [ ] Decide how to keep Android's own one-time "Viewing full screen" panel from covering the next turn. It appears the first time any app on the phone hides the navigation bar, and stays until the rider taps Got it, which auto-dim can trigger while moving (`app/src/main/java/net/techbuz/ridehud/ui/ride/ImmersiveBars.kt`).
- [ ] Persist or hold `rideHasMoved` inside `NavigationService` so the first-ride Battery Saver setup popup still stays suppressed at a red light even if the activity is killed and recreated mid-ride (`RideHudAppViewModel.kt`, `NavigationService.kt`).

### Layer 3 deployment rename (Radr -> RideHud)
All repository code, workflow, schema, tooling, Gradle/native property, and doc changes are done; only external cutover steps remain before retiring old `radr-*` resources.
- [ ] Retire the old `radr-*` cloud resources once production runs on the new ones.
- [ ] If using GCP or Hetzner monthly builds, recreate `ridehud-builder-vpc` / `ridehud-builder-subnet` / `ridehud-builder-allow-iap-ssh`, update any `radr-r2-*` Keychain entries, and clean up old `radr-builder-*` resources.
