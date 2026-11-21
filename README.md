# Local iOS App Refresh on Garuda Linux

## Project status

This document is the current project plan. Implementation has not started from
this reset. The target is the user's local Garuda Linux PC, not an Oracle VPS.
The user will start an on-demand refresh from an iPhone Shortcut. Splice remains
the signing and refresh engine.

The setup must be validated on the actual Garuda PC and iPhone 12 running iOS
26.7. Do not assume that Linux Wi-Fi synchronization or iOS compatibility works
until it has been demonstrated on those devices.

## Goal

Provide a safe **Refresh now** action on the iPhone. When the user runs the
Shortcut at home, it asks the Garuda PC to refresh apps already managed by
Splice. The PC runs a fixed local command and returns the real result. The
Shortcut does not install apps, perform Apple authentication, or send Apple
credentials.

Splice's built-in per-user refresh service may also run on a schedule as a
backup. It is not a custom scheduler. The Shortcut is an on-demand trigger; it
does not replace the need for the PC and iPhone to be available for refreshes.

## Intended architecture

```text
iPhone 12: user runs “Refresh now” Shortcut
                     |
             local home Wi-Fi / SSH
                     |
Garuda PC: restricted refresh command
                     |
             Splice CLI and account state
                     |
          usbmuxd / libimobiledevice
                     |
        iPhone over Wi-Fi synchronization

Optional: Splice's own per-user systemd timer for scheduled refreshes
```

The Shortcut should use iOS Shortcuts' SSH action if it is available on the
phone's installed iOS version. It must connect only to the PC on the trusted
home network. The server-side command must be fixed and narrowly authorized;
the Shortcut must not accept a shell command or file path as input.

The Splice project currently documents a `refresh` command, a one-pass daemon
mode, Wi-Fi transport, and a Linux systemd user service. Verify all arguments
against the installed binary's `--help` output before writing the wrapper. The
installed release is authoritative for its exact syntax. The current Splice
documentation describes a six-hour default service interval and Wi-Fi use
after USB pairing, with the PC and phone on the same network.

## Operating requirements

### Garuda PC

- The PC must be awake, powered on, connected to the home network, and running
  the user's Splice setup when a refresh is requested.
- A Shortcut cannot reach a powered-off or network-disconnected PC.
- The scheduled Splice service also cannot run while the PC is off or asleep.
  Do not assume missed runs are automatically recovered; check app expiry after
  the PC returns.
- Inspect the actual Garuda release, architecture, Python version, systemd,
  installed packages, and existing Splice files before changing anything.
- Use Garuda/Arch package names and tools. Never run Ubuntu `apt` commands on
  Garuda. Check package availability before proposing installation.
- Do not change SSH, firewall, network, power, or sleep settings as part of an
  automatic setup. Inspect first and get the user's approval before changing
  host settings or installing packages.

### iPhone and wireless connection

- Initial device trust and USB pairing are a manual user action.
- Splice documents USB pairing followed by enabling Wi-Fi synchronization and
  then using Wi-Fi with both devices on the same network.
- The Splice documentation names Finder on macOS and iTunes on Windows for the
  Wi-Fi synchronization toggle; it does not establish a Garuda-specific way to
  enable that setting. Verify a supported method for this target before treating
  Wi-Fi refresh as available. Do not guess that `idevicepair wifi on` is valid.
- Prove device discovery and communication with USB disconnected. USB detection
  alone does not prove that wireless refresh works.
- Test iOS 26.7 on the actual iPhone. Older iOS results are not sufficient.

### Apple account and application data

- The user performs `splice login` directly and completes any Apple two-factor
  challenge. Never automate login or place a password/code in the Shortcut,
  script, command arguments, configuration examples, or logs.
- Free-account provisioning expires after about seven days. Splice documents a
  six-hour default service interval and tracks the current App ID quota. Verify
  current account limits during real use; never claim an app was refreshed
  unless Splice completed successfully and reported the result.
- Start with one IPA. Do not uninstall an existing app before an update.
- In-place updates can preserve data only when the bundle identifier, signing
  identity, entitlements, and container remain compatible. Data preservation is
  not guaranteed if those properties differ. Never silently change a bundle ID.
- Keep the number of apps within the free account's current Apple limits.

## Security requirements

- Keep the SSH trigger on the home LAN. Do not forward its port from the public
  internet and do not expose a public management API.
- Use key-based SSH access where Shortcuts supports it. Restrict the key/account
  to the fixed refresh wrapper if the host supports command restrictions. Never
  grant the Shortcut arbitrary shell access just to start a refresh.
- Do not put the Splice Apple login or authentication state on the iPhone.
  Splice state and the scheduled service must belong to the same ordinary Linux
  user; do not run them as root.
- Keep credentials, pairing records, private keys, IPA files, signed artifacts,
  and private logs out of Git. Protect local runtime directories and config.
- Keep `.env.example` and settings examples free of real credentials, device
  identifiers, and user-specific absolute paths. Ignore local `.env`, local
  settings, `bin/splice`, IPA files, pairing data, and private logs.
- The refresh wrapper takes no user-controlled command arguments, uses a
  timeout, captures output and exit status, and does not report success merely
  because a process started.
- Prevent or detect simultaneous manual and scheduled refreshes. Verify whether
  the installed Splice release already serializes these operations before
  enabling both triggers.

## Implementation roadmap

Work in order. Stop after each milestone for review; do not continue to device,
authentication, or host-changing actions without the user's approval.

### Milestone 1 — Repository foundation

- Inspect the repository and current Garuda environment without modifying the
  host.
- Create only the needed repository structure, `.gitignore`, `.env.example`,
  `AGENTS.md`, and example settings.
- Add a small fixed refresh wrapper only when its command contract is known;
  otherwise leave it for Milestone 3.
- Add ordinary tests for configuration and wrapper success/failure using mocks.
- Do not pair a device, authenticate with Apple, install host packages, or
  install anything on the iPhone.

### Milestone 2 — Garuda host and Splice readiness

- Report the inspected OS version, architecture, Python, systemd, relevant
  installed packages, current `usbmuxd` state, and whether Splice already exists.
- Verify Garuda package names and availability before any package installation.
- Inspect the official Splice release and artifact integrity. Install only to a
  documented user-owned project path, checking any existing binary first.
- Verify `splice --version` and the installed `--help` output for `refresh`,
  `daemon`, Wi-Fi options, JSON output, and service management.
- Do not run `splice login`, install an IPA, or contact the iPhone in this
  milestone.

### Milestone 3 — Safe local refresh command

- Implement a fixed wrapper that runs the verified Splice refresh operation as
  the user's Splice account owner.
- Capture output, set a timeout, return the actual exit status, and log useful
  results without credentials.
- Add tests with a mocked Splice executable for success, failure, timeout, and
  overlapping requests. Do not use real Apple credentials or a device in unit
  tests.
- Confirm the wrapper can be invoked through a narrowly restricted local SSH
  path without exposing SSH to the public internet.

### Milestone 4 — Manual pairing and Wi-Fi validation

- First confirm the supported way to enable Wi-Fi synchronization for the
  Garuda target. If that is unclear, stop and agree on a supported setup path.
- The user connects and unlocks the iPhone over USB, accepts Trust This
  Computer, enters the passcode, and performs pairing manually.
- The user enables Wi-Fi synchronization using the verified supported method.
- Verify detection over USB, then disconnect USB and verify Splice discovery and
  communication over the home Wi-Fi network.
- Never automate pairing, trust, pairing-record removal, or network changes.

### Milestone 5 — First signed app

- The user completes Apple login and two-factor authentication directly in
  Splice.
- Install one selected IPA using syntax verified from the installed release.
- Verify Splice's actual result and that the app launches.
- Test an in-place update only when the user chooses an app and accepts the
  data-compatibility limitation. Never uninstall first.

### Milestone 6 — iPhone Shortcut

- Create a user-run **Refresh now** Shortcut that connects to the Garuda PC over
  the home LAN and invokes only the fixed wrapper.
- Show the actual completed result or a clear connection/refresh failure.
- Test PC-offline, iPhone-unreachable, command-failure, and successful-refresh
  cases. Keep the shortcut key and host details out of Git.
- The Shortcut is a manual trigger; it cannot run while the PC is off or the
  iPhone cannot reach it.

### Milestone 7 — Optional scheduled backup and full verification

- After confirming safe interaction with the Shortcut trigger, optionally
  install Splice's own per-user service and timer. Do not build a second
  scheduler.
- Verify service ownership, timer interval, service status, logs, and behavior
  after PC restart. Do not change login linger, power, or sleep settings without
  explicit approval.
- With USB disconnected, verify a real Wi-Fi refresh, a Shortcut-triggered
  refresh, and—if enabled—an observed scheduled refresh.
- Confirm the app still launches and record any data-preservation result and
  limitations.

## Repository shape

Keep the implementation small. Prefer Splice, one fixed shell wrapper, tests,
and the Shortcut over a custom signing engine, second scheduler, or management
API. Add Python modules only for a demonstrated need.

```text
README.md
AGENTS.md
.gitignore
.env.example
config/settings.example.json
scripts/check_host.sh
scripts/install_splice.sh
scripts/refresh_now.sh
ipas/.gitkeep
logs/.gitkeep
data/.gitkeep
bin/splice                 # installed binary; ignored by Git
tests/                     # mocked, hardware-independent tests
```

Do not create empty or fake implementations just to fill this tree. Keep local
settings, pairing state, logs, IPAs, and installed binaries out of version
control.

## Acceptance criteria

- Garuda host compatibility and required packages are checked before changes.
- Splice's installed version and actual CLI syntax are recorded.
- Manual USB trust/pairing is completed by the user and survives ordinary PC
  restarts without deleting its pairing record.
- The iPhone is discovered and refreshable over Wi-Fi with USB disconnected.
- One app installs and launches; an update does not uninstall first.
- Tapping the iPhone Shortcut invokes only the approved refresh operation and
  reports Splice's real completed result.
- If enabled, the Splice user service runs under the same user and a real
  scheduled refresh is observed.
- No credentials, pairing records, IPA files, signed artifacts, or sensitive
  logs enter Git. No public SSH/API endpoint is exposed.
- Any Garuda-specific or iOS 26.7 limitations are documented from actual tests.

## Known limits

- A refresh cannot happen while the Garuda PC is off, asleep, disconnected from
  the network, or unable to reach the iPhone.
- A Shortcut tap is not a background refresh; the user must run it. The optional
  Splice timer is the automatic backup.
- Free-account provisioning expires after about seven days. If refreshes are
  missed long enough, apps can stop launching until refreshed.
- Wi-Fi synchronization and discovery may fail after network changes or device
  restarts. A VPN does not automatically provide local device discovery.
- Compatibility with iOS 26.7 and the Garuda Linux release must be demonstrated
  on the actual hardware.
- App data preservation depends on signing and app identity compatibility.

## Official references

- Splice CLI, Wi-Fi, and service documentation: <https://github.com/franklintra/splice>
- Apple Shortcuts User Guide: <https://support.apple.com/guide/shortcuts/welcome/ios>
- Apple Developer account help: <https://developer.apple.com/help/account/>
- libimobiledevice: <https://github.com/libimobiledevice/libimobiledevice>
- usbmuxd: <https://github.com/libimobiledevice/usbmuxd>
