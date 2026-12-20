# Svitlo Poltava — Signed Updates

This repository is the **public distribution channel** for the Svitlo Poltava Android application.

It is intentionally separate from the private source repository:
- Private source repository: `Sergiys23/svitlo-poltava`
- Public distribution repository: `Sergiys23/svitlo-poltava-updates`

## What belongs here

Only public release artifacts and signed update metadata:
- APK release files
- signed release manifests
- signed electricity schedule payloads
- public signing-key metadata and rotation information

No application source code, credentials, access tokens, keystores, or private signing keys belong here.

## Planned layout

```text
latest.json
latest.sig
schedule/schedule.json
schedule/schedule.sig
releases/<version>/app-release.apk
releases/<version>/manifest.json
releases/<version>/manifest.sig
keys/public-key-info.json
```

Files will be published only by a controlled workflow from the private source repository. The Android application must verify the detached Ed25519 signature over the exact downloaded bytes before trusting a manifest or schedule. APK integrity is additionally checked with SHA-256; Android package signing remains the installation trust mechanism.

## Important

This repository is being initialized. A missing or invalid signature must be treated by clients as an update verification failure, never as permission to trust unsigned content.

The legacy update endpoint must remain available until a compatible signed-update app version has been released and tested.
