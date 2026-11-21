iOS Auto-Signer — Self-Hosted Wireless App Refresh

Project specification for Codex and AI coding agents

Build a reliable, self-hosted iOS app signing and automatic refresh system using Ubuntu Server, Splice CLI, and an iPhone 12 running iOS 26.7.

This README is the project’s single source of truth. Read it completely before creating, modifying, or executing anything.

⸻

Table of Contents

1. Project Overview
2. Goals and Requirements
3. System Architecture
4. Technology Stack
5. Repository Structure
6. AI Agent Rules
7. Device and Server Prerequisites
8. Phase 1 — Host Preparation
9. Phase 2 — Splice Installation
10. Phase 3 — Device Pairing and Wireless Connectivity
11. Phase 4 — Signing and Installation
12. Phase 5 — Automatic Refresh
13. Phase 6 — Optional Management API
14. Security Requirements
15. Logging and Error Handling
16. Testing and Acceptance Criteria
17. Known Limitations
18. Implementation Roadmap
19. Official References

⸻

1. Project Overview

The goal is to create a self-hosted system that automatically signs and refreshes sideloaded iOS applications using a free Apple developer account.

The system runs continuously on an Ubuntu server and communicates with an iPhone 12 over Wi-Fi.

The user should not need to:

* Connect the iPhone to USB every time an app expires.
* Manually sign applications every seven days.
* Open a terminal to perform routine refreshes.
* Reinstall applications manually.
* Keep a computer interface open.

The initial USB connection is required for device trust and Wi-Fi synchronization setup.

Target Environment

Component	Specification
Server OS	Ubuntu Server 22.04 / 24.04 LTS
Device	iPhone 12
iOS	26.7
Signing account	Free Apple Account
Signing engine	Splice CLI
Device communication	libimobiledevice / usbmuxd
Network	Wi-Fi, optionally Tailscale
Service manager	systemd
Language for custom tooling	Python 3.11+
Automation	Splice background daemon

iOS 26.7 compatibility must be tested on the actual device. Do not assume compatibility merely because an older iOS version works.

⸻

2. Goals and Requirements

Primary Features

1. Install multiple .ipa applications.
2. Support the free-account limit of up to three installed apps per device.
3. Sign applications using Apple’s free developer provisioning.
4. Automatically refresh applications before their provisioning profiles expire.
5. Communicate with the iPhone wirelessly after initial USB pairing and Wi-Fi synchronization setup.
6. Run continuously in the background without requiring an open terminal.
7. Preserve application data when updating an existing installation.
8. Provide clear logs and error reporting.
9. Support server restart and recovery without losing configuration.
10. Provide an optional authenticated management interface in a future phase.

Important Design Decision

Use Splice as the signing and refresh engine.

Do not recreate Apple’s signing process, authentication protocol, provisioning workflow, or device communication layer.

Splice already provides these capabilities.

Official repository:

https://github.com/franklintra/splice

⸻

3. System Architecture

High-Level Architecture

                  iPhone 12
                 iOS 26.7
                      |
                      |
              Wi-Fi Synchronization
                      |
                      |
              Ubuntu Server
                      |
          +-----------+-----------+
          |                       |
          |                       |
      Splice CLI              usbmuxd
          |                       |
          |                       |
     Apple Account          libimobiledevice
          |                       |
          |                       |
    Apple Signing API        iPhone Connection
          |
          |
    Signing / Refresh
          |
          |
    Existing iOS Apps

Main Components

1. Splice CLI

Responsible for:

* Apple account authentication.
* Two-factor authentication.
* Certificate and provisioning profile management.
* IPA signing.
* App installation.
* App refresh.
* Background refresh scheduling.

2. usbmuxd and libimobiledevice

Responsible for communication between Ubuntu and the iPhone.

3. systemd

Responsible for keeping the automatic refresh service running.

4. Optional Tailscale

Provides private remote access to the Ubuntu server.

Important: Tailscale connectivity does not automatically guarantee that iPhone wireless device discovery will work across different networks. Wireless installation must be tested independently.

⸻

4. Technology Stack

Technology	Purpose
Splice	Signing and automatic refresh
Ubuntu Server	Host operating system
Python 3.11+	Optional management tooling
systemd	Background service management
usbmuxd	Apple device communication
libimobiledevice	Device discovery and management
Tailscale	Optional private remote administration
Git	Version control

Anisette

Splice can generate Anisette information locally.

A remote Anisette server is optional and must not be introduced as a mandatory dependency.

Only configure anisette-v3-server if there is a verified reason to use remote Anisette.

Official repository:

https://github.com/Dadoum/anisette-v3-server

⸻

5. Repository Structure

Use the following structure:

ios-autosigner/
│
├── README.md
├── AGENTS.md
├── .gitignore
├── .env.example
│
├── config/
│   └── settings.example.json
│
├── scripts/
│   ├── setup_host.sh
│   ├── install_splice.sh
│   ├── check_device.sh
│   └── health_check.sh
│
├── bin/
│   └── splice
│
├── ipas/
│   └── .gitkeep
│
├── logs/
│   └── .gitkeep
│
├── data/
│   └── .gitkeep
│
├── deploy/
│   └── README.md
│
├── src/
│   └── autosigner/
│       ├── __init__.py
│       ├── config.py
│       ├── signer.py
│       ├── device.py
│       ├── scheduler.py
│       ├── logger.py
│       └── main.py
│
└── tests/
    ├── test_config.py
    ├── test_signer.py
    ├── test_device.py
    └── test_scheduler.py

Do not create unnecessary files or modules just to fill the directory structure.

The Python application is optional management tooling, not a replacement for Splice.

⸻

6. AI Agent Rules

These rules are mandatory for Codex and every other AI coding agent working on this repository.

6.1 General Rules

1. Read this README and AGENTS.md before starting work.
2. Follow the existing architecture.
3. Do not replace Splice with another signing engine without explicit approval.
4. Do not introduce unnecessary dependencies.
5. Prefer simple, maintainable implementations.
6. Do not create placeholder implementations that pretend to work.
7. Never claim that a command works without verifying its actual syntax.
8. Check official documentation and the installed CLI’s --help output before implementing command wrappers.
9. Explain significant architectural changes before making them.
10. Keep the documentation synchronized with implementation changes.

6.2 Hardware Safety

The agent must NEVER automatically execute:

* idevicepair pair
* Apple ID login commands requiring interaction.
* Two-factor authentication commands.
* Device trust operations.
* Commands that remove pairing records.
* Commands that uninstall existing applications.
* Commands that reset the iPhone.
* Commands that modify system networking without explicit approval.

These operations require user participation.

The agent may create scripts documenting and preparing these operations, but must not execute them automatically.

6.3 Server Safety

1. Do not modify SSH configuration.
2. Do not disable UFW or other firewall protections.
3. Do not expose management services publicly.
4. Do not bind management APIs to 0.0.0.0.
5. Do not use sudo unnecessarily.
6. Never overwrite existing configuration files without checking their contents.
7. Never delete existing application data or signing credentials.
8. Do not restart or stop unrelated server services.
9. Do not assume the server has unlimited resources.

6.4 Secrets and Configuration

Never hardcode:

* Apple Account credentials.
* Apple authentication tokens.
* Device UDID.
* API secrets.
* Tailscale IP addresses.
* Absolute user-specific paths.

Use environment variables or protected configuration files.

Provide .env.example containing placeholders only.

Never commit:

* .env
* Apple authentication state.
* Private keys.
* IPA files.
* Signed application artifacts.
* Device pairing records.
* Private logs containing sensitive information.

6.5 Coding Standards

* Use Python type hints.
* Use pathlib for filesystem operations.
* Use subprocess.run() with argument arrays, never shell interpolation for user-controlled input.
* Set command timeouts.
* Capture stdout and stderr.
* Handle non-zero exit codes.
* Never expose credentials in logs.
* Use structured logging.
* Write unit tests for custom Python functionality.
* Separate hardware-dependent tests from ordinary unit tests.

6.6 Implementation Discipline

Work in small, independently testable phases.

After completing each phase:

1. Explain what was created.
2. List the files changed.
3. Run relevant tests.
4. Report actual results.
5. Identify any manual action required from the user.
6. Wait for approval before moving to hardware-dependent or destructive operations.

⸻

7. Device and Server Prerequisites

Ubuntu Server

Required packages:

sudo apt update
sudo apt install -y \
    curl \
    wget \
    git \
    jq \
    unzip \
    python3 \
    python3-pip \
    python3-venv \
    usbmuxd \
    libimobiledevice6 \
    libimobiledevice-utils \
    libplist-2.0-4

Package names may differ depending on the Ubuntu release. Verify availability before installing.

iPhone

Requirements:

* iPhone 12.
* iOS 26.7.
* A trusted USB connection during initial setup.
* Developer Mode enabled when required.
* Wi-Fi synchronization enabled.
* A stable network connection.

Apple Account

Use a secondary Apple Account if possible.

Free-account limitations documented by Apple include:

* Up to 10 App IDs, expiring after seven days.
* Up to three registered devices, expiring after seven days.
* Up to three installed apps per device.
* Provisioning profiles expire after seven days.

These limits are imposed by Apple and are not configurable by this project.

Official documentation:

https://developer.apple.com/help/account/

⸻

8. Phase 1 — Host Preparation

Create scripts/setup_host.sh.

Responsibilities:

1. Detect Ubuntu version.
2. Check required packages.
3. Check whether usbmuxd is installed and running.
4. Verify Python availability.
5. Create project directories.
6. Verify write permissions.
7. Report missing dependencies.
8. Avoid changing system settings without approval.

The script must be safe to run more than once.

It must not:

* Pair an iPhone.
* Log into Apple.
* Install applications.
* Reset networking.
* Delete existing files.

Expected Verification

python3 --version
ideviceinfo --help
systemctl status usbmuxd

Report the results without treating a failed device connection as a package installation failure.

⸻

9. Phase 2 — Splice Installation

Use the official Splice repository:

https://github.com/franklintra/splice

Create scripts/install_splice.sh.

Responsibilities:

1. Detect the server architecture.
2. Obtain a compatible official Splice Linux release.
3. Verify the downloaded artifact.
4. Install the binary under the project directory or another documented user-owned location.
5. Make the binary executable.
6. Verify installation using:

splice --version

7. Display the installed version.
8. Check the available commands.

The script must not:

* Perform Apple Account authentication.
* Run an installation against the iPhone.
* Replace an existing binary without checking it.
* Download arbitrary binaries from unofficial sources.

CLI Reference

The current Splice CLI provides commands including:

splice login
splice logout
splice install
splice refresh
splice list
splice daemon
splice service
splice version

Global options include:

splice --help
splice --json
splice --anisette-server URL

The precise arguments and option placement must be verified against the installed release before implementation.

⸻

10. Phase 3 — Device Pairing and Wireless Connectivity

This phase requires manual user participation.

Initial USB Setup

1. Connect the iPhone to Ubuntu using USB.
2. Unlock the iPhone.
3. Accept the Trust This Computer prompt.
4. Enter the device passcode.
5. Verify that the device is detected.

Example:

idevice_id -l

Inspect device information:

ideviceinfo

Enable Wi-Fi Synchronization

The device must be configured to synchronize over Wi-Fi.

Use the appropriate computer-side synchronization settings where available.

Do not assume that running:

idevicepair wifi on

enables Wi-Fi synchronization. This is not a valid documented command.

Wireless Verification

Disconnect USB only after initial setup.

Test device discovery and connectivity through Splice.

Use the actual CLI syntax documented by the installed release.

The verification must establish:

* Device discovery.
* Device identification.
* Network transport availability.
* Successful communication.
* Successful application installation over Wi-Fi.

A successful ideviceinfo command alone does not prove that Splice can install applications wirelessly.

Network Considerations

Wi-Fi synchronization and Tailscale are separate mechanisms.

The initial implementation must first establish reliable Wi-Fi synchronization on the same local network.

Only after that works should remote VPN connectivity be investigated.

Do not claim that a VPN automatically provides Bonjour/mDNS device discovery across networks.

⸻

11. Phase 4 — Signing and Installation

Apple Authentication

Perform the initial login manually:

splice login

Follow Apple’s authentication and two-factor authentication process.

Never place the Apple password or verification code in scripts, command-line arguments, or source code.

Splice should manage its own authentication state.

Install an IPA

Example:

splice install ./ipas/example.ipa

If multiple devices are connected, select the intended device using the supported --udid option.

For wireless transport, use the documented --wifi option where appropriate.

Verify the exact syntax with:

splice install --help

Multiple Applications

Support up to three installed applications for the free-account target.

Requirements:

1. Discover .ipa files in the configured directory.
2. Sort them deterministically.
3. Validate that files exist and are readable.
4. Process applications independently.
5. Record success or failure for every application.
6. Avoid exceeding Apple’s App ID quota.
7. Do not uninstall applications before updating them.

Data Preservation

The intended behavior is in-place updating of an existing application with the same bundle identifier and compatible signing identity.

Do not uninstall an application before attempting an update.

Important: Data preservation cannot be guaranteed if the bundle identifier, signing identity, entitlements, or application container compatibility changes.

Do not silently modify bundle identifiers.

⸻

12. Phase 5 — Automatic Refresh

Use Splice’s built-in background refresh service.

Do not build a second scheduler unless there is a demonstrated requirement.

Installation

After successful manual login:

splice service install

The documented default refresh interval is six hours.

An alternative interval can be configured:

splice service install --interval 10800

Service Management

Check status:

splice service status

Uninstall the service:

splice service uninstall

The service uses a systemd user service and timer on Linux.

Requirements

* Refresh applications before their seven-day provisioning expiration.
* Avoid unnecessary signing operations.
* Handle temporarily unavailable devices.
* Retry transient failures safely.
* Avoid simultaneous refresh operations against the same device.
* Log every refresh attempt.
* Preserve the previous working installation when a refresh fails.

Important

The automatic service must run under the same Linux user that owns the Splice authentication state.

Do not configure it under root while Apple authentication was performed under another user.

Verify the actual systemd user service and timer after installation.

⸻

13. Phase 6 — Optional Management API

This phase is optional and must not block the core signing system.

Only implement it after the Splice CLI and background refresh service work reliably.

Possible functionality:

* GET /status
* GET /apps
* POST /refresh
* GET /logs

API Requirements

If implemented:

1. Use FastAPI.
2. Authenticate every management endpoint.
3. Use a strong random API secret.
4. Read configuration from environment variables.
5. Bind only to localhost or an explicitly configured private interface.
6. Never bind to 0.0.0.0.
7. Use a concurrency lock for refresh operations.
8. Return HTTP 429 when another refresh operation is active.
9. Use command timeouts.
10. Return per-application results.
11. Never expose Apple credentials or session tokens.
12. Never allow arbitrary command execution through API parameters.

Suggested Response

{
  "status": "completed",
  "device": "iPhone 12",
  "results": [
    {
      "app": "Example App",
      "status": "success"
    },
    {
      "app": "Second App",
      "status": "failed",
      "error": "Device unavailable"
    }
  ]
}

The API must report actual Splice results, not infer success from a command being launched.

API Security

* Require authentication.
* Use HTTPS when exposed beyond localhost.
* Prefer Tailscale for private remote administration.
* Rate-limit requests.
* Validate all file paths.
* Never accept arbitrary shell commands.
* Do not expose the API to the public internet.

⸻

14. Security Requirements

Security is a core requirement, not an optional enhancement.

Credential Protection

* Use Splice’s supported credential storage.
* Restrict access to authentication files.
* Never print credentials in logs.
* Never commit authentication state to Git.

Filesystem Protection

Recommended permissions:

chmod 700 data
chmod 700 logs
chmod 700 ipas

Git Ignore

The .gitignore must include:

.env
.venv/
__pycache__/
*.py[cod]
.pytest_cache/
ipas/*.ipa
signed/*.ipa
logs/*
!logs/.gitkeep
data/*
!data/.gitkeep
bin/splice
*.log
.DS_Store

Network Protection

* Do not expose signing or management interfaces publicly.
* Keep Anisette local unless remote operation is necessary.
* Do not disable existing firewall rules.
* Do not assume VPN connectivity means device pairing works.

⸻

15. Logging and Error Handling

Every operation must produce a meaningful result.

Required Log Events

* Application startup.
* Splice version detection.
* Device discovery.
* Device connection failure.
* Signing started.
* Signing completed.
* Signing failed.
* Refresh started.
* Refresh completed.
* Refresh skipped.
* Apple authentication failure.
* Quota exhaustion.
* Service startup and shutdown.

Error Categories

Error	Expected Behavior
Device unavailable	Retry later
Network failure	Report and retry
Apple authentication failure	Request manual intervention
2FA required	Notify user
App ID quota exhausted	Stop and report
IPA invalid	Skip that IPA and report
Signing failure	Preserve existing installation
Service failure	Record error and recover safely

Never report a successful refresh unless the underlying command has completed successfully and its result has been verified.

⸻

16. Testing and Acceptance Criteria

The project is not complete merely because the scripts have been generated.

Phase A — Environment

* [ ]	Ubuntu version detected.
* [ ]	Dependencies verified.
* [ ]	Project directories created.
* [ ]	File permissions checked.
* [ ]	Splice installed.
* [ ]	Splice version verified.

Phase B — Device

* [ ]	iPhone detected over USB.
* [ ]	Initial trust completed manually.
* [ ]	Wi-Fi synchronization configured.
* [ ]	iPhone detected after disconnecting USB.
* [ ]	Splice can communicate with the iPhone wirelessly.

Phase C — Signing

* [ ]	Apple Account authentication completed.
* [ ]	Two-factor authentication completed.
* [ ]	First IPA successfully installed.
* [ ]	Existing app can be updated.
* [ ]	App launches after installation.
* [ ]	Existing app data remains intact where signing compatibility permits.

Phase D — Automation

* [ ]	Splice background service installed.
* [ ]	systemd user service active.
* [ ]	Refresh timer configured.
* [ ]	Refresh succeeds without an open terminal.
* [ ]	Temporary network failures are handled.
* [ ]	Logs are available.
* [ ]	Server restart does not destroy configuration.

Phase E — Optional API

* [ ]	Authentication works.
* [ ]	Unauthenticated requests are rejected.
* [ ]	Concurrent refresh requests are rejected.
* [ ]	Individual application results are returned.
* [ ]	API is not publicly exposed.

Final Acceptance

The project is considered operational when an installed application can be refreshed wirelessly by the Ubuntu server without requiring a USB connection, and the application continues to launch with its existing data intact.

Automatic operation must also be demonstrated through an actual scheduled refresh.

⸻

17. Known Limitations

1. Free Apple developer provisioning expires after approximately seven days.
2. Apple limits the number of App IDs and installed apps.
3. The iPhone must be reachable when a wireless refresh is attempted.
4. iOS may restrict network activity when the device is locked.
5. Wi-Fi synchronization may fail after network changes or device restarts.
6. Tailscale does not automatically solve wireless device discovery.
7. iOS 26.7 compatibility must be validated on actual hardware.
8. Apple may require renewed authentication or 2FA.
9. App data preservation depends on bundle identifiers, signing identity, entitlements, and installation compatibility.
10. No system can guarantee uninterrupted operation if Apple’s authentication services or the device become unavailable.

⸻

18. Implementation Roadmap

Codex must follow this order.

Milestone 1 — Repository Foundation

* Inspect the environment.
* Create the repository structure.
* Create .gitignore.
* Create .env.example.
* Create AGENTS.md.
* Implement configuration handling.
* Add basic tests.

Do not interact with the iPhone.

Milestone 2 — Splice Integration

* Install and verify Splice.
* Implement a safe CLI wrapper.
* Capture output and errors.
* Add timeout handling.
* Add mocked unit tests.

Do not perform Apple login automatically.

Milestone 3 — Device Detection

* Implement device discovery.
* Verify USB connectivity.
* Document manual pairing.
* Test wireless discovery after the user completes setup.

Do not modify device pairing automatically.

Milestone 4 — Application Management

* Implement IPA discovery.
* Validate input files.
* Implement installation.
* Implement per-app result reporting.
* Test existing-app updates.

Milestone 5 — Automatic Refresh

* Configure Splice background service.
* Verify systemd user service.
* Verify refresh scheduling.
* Test recovery after temporary failures.

Milestone 6 — Optional Management API

Only if requested:

* Build FastAPI endpoints.
* Add authentication.
* Add concurrency protection.
* Add status reporting.
* Add optional notifications.

Milestone 7 — Final Verification

* Run all unit tests.
* Verify actual wireless installation.
* Verify automatic refresh.
* Inspect logs.
* Document remaining limitations.

⸻

19. Official References

Always prefer these repositories and official documentation over outdated tutorials.

Resource	URL
Splice	https://github.com/franklintra/splice
Original Sideloader	https://github.com/Dadoum/Sideloader
Anisette v3 Server	https://github.com/Dadoum/anisette-v3-server
libimobiledevice	https://github.com/libimobiledevice/libimobiledevice
Apple Developer Account	https://developer.apple.com/help/account/
Tailscale	https://tailscale.com/kb/
FastAPI	https://fastapi.tiangolo.com/

⸻

Final Instructions to Codex

You are the senior engineer responsible for implementing this project.

Do not attempt to generate the entire system in one step.

Start with Milestone 1 only.

Before writing files:

1. Inspect the current workspace.
2. Identify existing files and configurations.
3. Check the available operating system and Python version.
4. Identify any existing Splice installation.
5. Report any architectural conflicts.

Then implement Milestone 1.

After implementation, run the relevant tests and provide a concise report containing:

* Files created or modified.
* Features implemented.
* Tests executed and their actual results.
* Outstanding issues.
* Any manual actions required.

Do not proceed to Milestone 2 until Milestone 1 has been reviewed.

Correctness, security, reliability, and preservation of existing iPhone application data take priority over implementation speed.
