# Position MQTT

iPhone app for CCA Room 140. It hears the four Kontakt beacons, picks the zone you are standing in, and publishes that zone to the room broker at `pi02zigbee.lan`.

Install the test version with **TestFlight**. You do not need a Mac or Xcode. The phone needs **iOS 17** or later.

The instructor sends a TestFlight invitation by email, or a link. Open that on the iPhone.

## Install TestFlight

1. On the iPhone, open the App Store.
2. Search for **TestFlight**.
3. Install the app published by Apple.
4. Open TestFlight. Sign in with your Apple ID if it asks.

## Install the test version

1. On the iPhone, open the instructor’s email or link.
2. Tap **View in TestFlight**.
3. Tap **Accept**, then **Install** next to **Position MQTT**.
4. When it finishes, open **Position MQTT** from the home screen.

If TestFlight says the build is not available, wait until the instructor turns the test on, then pull down to refresh.

A test build expires after 90 days. When a newer build is ready, TestFlight shows **Update**. Install that.

## On first launch

1. Allow **Location** and **Local Network**.
2. Join the room Wi-Fi, the same network as `pi02zigbee.lan`.
3. Copy **Settings → General → About → Wi-Fi Address**, paste it into the app, and tap **Use this MAC**. The broker uses that address to tell the phones apart. iOS does not let the app read it.

## What it sends

The broker is `pi02zigbee.lan`, port **1883**, with no username. Topic prefix: `/cca/r140/iphone/`.

| Topic | Body |
|---|---|
| `/cca/r140/iphone/{MAC}/position` | zone, as JSON by default |
| `/cca/r140/iphone/{MAC}/status` | `online`, or `offline` if the phone disconnects |

`{MAC}` is the Wi-Fi address you pasted, uppercase, with colons.

Default position body:

```json
{"mac":"AA:BB:CC:DD:EE:FF","x":1.827,"y":4.504,"region":"K01"}
```

`region` is `K01`, `K02`, `K03`, or `K04`. `x` and `y` are the beacon at the center of that zone, in metres from the bottom-left of the room.

Details: [SPECS.md](SPECS.md).
