<!-- Managed by Codela (usecodela.com). Edits here are replaced on the next update; remove a lesson from the Codela dashboard instead. -->

# Unsolicited wireless ADB auto-connects from discovery callbacks and reconnect loops [medium]

Don't auto-connect from mDNS discovery callbacks or promote USB devices to wireless by default; reconnect only opted-in known devices, throttled, preferring the mDNS port.

## What went wrong
Before the fix, several things started wireless ADB connections the user had not asked for. `autoWirelessPromote` defaulted to true. `DiscoveryService.onConnectFound` called `connectPaired` for every discovered service whenever `devices` was empty. `attemptAutoWifiReconnect` ran every 3s and tried `adb connect` to `lastKnownWifiIP`, every known device and every saved IP, first on port 5555 and then on the mDNS port. The fix's own comment calls the discovery-driven connect an aggressive "infinite loop". The commit is scoped `fix(usb)` and adds a menu action to restart ADB and recover USB, which points to these unsolicited connections disturbing USB use. The fix makes the following changes. Wireless promotion is off by default. The discovery callback only caches the IP; its comment says the dynamic port is kept for an explicit or safe reconnect. Auto-reconnect is limited to known devices with `autoConnect` set, at most 2, throttled to 8s, and it uses the mDNS connect port when one is cached, otherwise the device's stored port.

## Why it matters
Background `adb connect` attempts that keep firing could put the app into a reconnect loop. Per the commit's `fix(usb)` scope, they disrupted the user's USB connection. The team had to add a manual action to restart ADB and recover USB.

## Evidence
- Commit message: "fix(usb): disable unsolicited autoWirelessPromote and add USB/ADB recovery menu action"
- `@AppStorage("autoWirelessPromote")` default changed from true to false
- onConnectFound previously ran `if self.devices.isEmpty { ... await self.connectPaired(host: ip, port: port) }`. It now only sets `lastKnownWifiIP`, with the comment "Do not aggressively auto-connect here in an infinite loop"
- attemptAutoWifiReconnect throttle changed up sharply. Candidates changed from all last, known and saved IPs (prefix 3, with both 5555 and the mDNS port tried) to `knownDevices.filter { $0.autoConnect }.prefix(2)`, using `getConnectPort(for:) ?? device.port`
- New menu items "Перезапустить ADB и восстановить USB" (Cmd+Shift+R) and "Сбросить ADB и восстановить USB" call `appState.resetUSBAndADB()`

## Applies when
- Adding or changing code in AppState or DiscoveryService that starts `adb connect` / `connectPaired` without a user action
- Changing the defaults of auto-connect or wireless-promotion settings
- Editing the periodic Wi-Fi reconnect logic or its candidate list

## Does not apply when
- A connection is started by an explicit user action, such as a connect button or the pairing flow
- Code only caches discovered IPs or ports without connecting

## Ways to fix
- Have discovery callbacks only record the discovered IP and connect port, and leave connecting to explicit or opted-in paths
- Keep wireless promotion opt-in (default off)
- Limit background reconnects to known devices the user marked autoConnect, cap how many are tried, and keep a meaningful throttle between attempts
- When the phone uses dynamic wireless debugging, prefer the cached mDNS connect port over a fixed 5555 rather than trying ports one after another
- Keep a user-facing way to reset ADB and recover USB when the connection state gets stuck

## Check before you finish
Answer from your diff; if the answer is no, fix it first: Does this diff leave discovery callbacks only caching the IP and port, with background reconnects limited to opted-in known devices and throttled? (no auto-connect from discovery → yes)
